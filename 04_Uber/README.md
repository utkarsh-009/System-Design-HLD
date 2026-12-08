![Uber High-Level Design](Uber.png)

# Uber — High-Level Design

A ride-sharing system connects a rider with a nearby available driver. The difficult part is coordinating rapidly changing locations, a human response to each offer, and concurrent requests without assigning the same driver to two rides.

This document follows the supplied architecture image. The [Hello Interview Uber breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber) is a supporting interview reference, particularly for the progression from fare estimation to matching and durable retries. The schemas, capacity assumptions, API examples, and transaction details below are illustrative implementation choices that make the diagram's safeguards concrete; they do not describe Uber's production implementation.

## 1. Problem Clarification and Requirements

### Clarification questions asked by the candidate

1. **Which part of the ride-sharing product are we designing?**

   Focus on fare estimation, ride requests, driver location updates, matching, and driver acceptance or decline. Return pickup details after assignment so the driver can navigate. Payments, reviews, scheduled rides, carpooling, and detailed navigation are outside this design. Basic completion and cancellation transitions are included only to explain when a driver becomes available again.

2. **Does requesting a ride immediately return a driver?**

   No. The rider first receives a fare ID, confirms it, and receives a ride ID in a searching state. The Match Queue and Ride Matching Service perform matching asynchronously. An accepted HTTP request means the system has durably recorded the work; it does not promise that a driver will accept.

3. **How do drivers receive offers, and how long may they respond?**

   The diagram uses a Notification Service with APNs / FCM. Offer one ride to one selected driver at a time and wait **up to 10 seconds**, bounded by the reservation deadline. Decline or timeout advances to the next candidate. Push delivery may be delayed, so the server must validate the offer even if the app still displays it.

4. **How fresh must driver positions be?**

   Use adaptive GPS pings rather than one fixed frequency for every driver. For estimation, assume an average five-second interval for online drivers and exclude positions older than 30 seconds. These values are assumptions. A stationary driver can report less frequently, but the freshness policy must account for that interval so a valid driver is not incorrectly removed.

5. **Which facts need strong consistency?**

   Nearby search can tolerate short delays and occasionally suggest an unavailable driver. Final assignment cannot: one driver must have at most one active ride, and one ride must have at most one assigned driver. PostgreSQL is the authority for these invariants. Redis reservations reduce conflicting offers; a TTL lock alone cannot enforce final assignment.

6. **Is this one global deployment or a regional system?**

   Follow the image: repeat the services, queues, and stores per geographic region. Assign each driver and ride one authoritative region. Search neighboring geographic shards near boundaries, while routing reservation and assignment to the driver's authority. An independent database in another region must not also assign that driver.

7. **What happens under high demand or a dependency outage?**

   Bound matching by an assumed **60-second overall deadline**, including queue time. If capacity or nearby supply is insufficient, expose an explicit failure rather than leaving the rider searching indefinitely. Retry recoverable work durably. When assignment authority is unavailable, pause or reject new assignments instead of guessing that a driver is free.

**Clarified problem statement:** Design a regional ride-sharing backend that creates server-owned fare quotes, durably queues confirmed ride requests, finds nearby drivers from fresh Redis GEO data, and offers each ride sequentially using 10-second driver reservations. Recover matching after crashes with durable workflows, and validate offers plus atomically assign ride and driver in PostgreSQL to prevent double booking.

### Functional requirements — what it does

- **Estimate a fare:** accept pickup and destination, obtain route/travel time from the Mapping API, and persist a quote with an expiry.
- **Request a ride:** validate the rider's quote, create a ride, and reliably enqueue matching work.
- **Maintain driver positions:** authenticate GPS updates, validate coordinates, update the geo index, and remove stale entries.
- **Find candidates:** search nearby geographic cells, consider availability, rank candidates, and widen the search when appropriate.
- **Offer and respond:** reserve one driver, notify them, process accept/decline, and try another candidate after decline or timeout.
- **Assign safely:** validate the current offer and deadline, commit assignment once, and return pickup details.
- **Recover work:** resume timers and retries after crashes without creating duplicate rides or assignments.

### Non-functional requirements — how well it works

The following targets are **design assumptions**, not measured results:

- **Latency:** fare estimate p95 below two seconds when mapping is healthy; ride-request acknowledgement p95 below 500 ms; accepted assignment or explicit matching failure within 60 seconds under supported load.
- **Throughput:** support the estimates below and localized demand bursts without unbounded queues.
- **Consistency:** approximate candidate discovery, strongly coordinated assignment at a regional primary.
- **Durability:** acknowledged ride creation and pending match work survive application restarts. Set database, queue, and workflow replication to meet the chosen failure model.
- **Availability:** target 99.9% for quote and ride-request APIs; correctness takes priority when the assignment database cannot be reached.
- **Scalability:** scale API instances and workers independently; partition location data geographically and preserve a single assignment authority.

## 2. Back-of-the-Envelope Estimation / Traffic Estimation

Assume **10 million ride requests/day**, **three fare estimates per ride request**, **one million drivers online on average**, and **five seconds between location updates on average**. Use a **4× peak factor** for request rates and location capacity planning. These are hypothetical aggregate figures across all regions, not claims about actual Uber traffic. Peak online-driver count and ping interval must be measured separately in a real deployment.

| Estimate | Calculation | Result |
| --- | --- | --- |
| Average ride requests | 10,000,000 / 86,400 | About 116 requests/sec |
| Peak ride requests | 116 × 4 | About 463 requests/sec |
| Average fare estimates | 30,000,000 / 86,400 | About 347 requests/sec |
| Peak fare estimates | 347 × 4 | About 1,389 requests/sec |
| Average location updates | 1,000,000 / 5 | 200,000 updates/sec |
| Peak location design load | 200,000 × 4 | 800,000 updates/sec |
| Average location updates/day | 200,000 × 86,400 | 17.28 billion updates/day |
| Peak location payload bandwidth | 800,000 × assumed 200 bytes | 160 MB/sec, excluding protocol overhead |
| Current location state | 1,000,000 × assumed 200 bytes | 200 MB logical state |
| Ride data created/day | 10,000,000 × assumed 1 KB | 10 GB/day before indexes and replication |
| Thirty days of ride records | 10 GB × 30 | 300 GB logical data |
| Illustrative peak offer attempts | 463 rides/sec × assumed 3 attempts/ride | About 1,389 attempts/sec |
| Searches in progress at peak | 463 rides/sec × assumed 30-second average | About 13,890 workflows |

The final row uses an assumed 30-second average matching duration, not the 60-second upper bound. If every request stayed searching for the full deadline, the corresponding envelope would be about 27,780 workflows. A workflow waiting on a driver does not need to occupy a dedicated worker thread.

**Implications for the architecture:** location traffic dominates request count. Keep the latest coordinate in Redis instead of persisting every ping into the transactional Ride / Fare DB. The 200 MB estimate excludes Redis object overhead, timestamp indexes, metadata, fragmentation, and replication. One replica doubles the stored copies before those overheads; it does not double write capacity. Estimate fare retention and workflow-history storage separately from ride storage.

Geographic shards distribute the location workload; replicas provide availability. No single Redis node or PostgreSQL primary is assumed to sustain the aggregate peak. Benchmark the actual commands, index sizes, cleanup work, and transaction contention before choosing shard counts.

An assumed **100,000 requests arriving over 10 seconds at one venue** would add 10,000 ride requests/sec locally, far above the aggregate steady peak above. A queue buffers that burst, but cannot manufacture drivers or make every request meet the deadline. Bound admission, expire old matching requests, and scale regional workers based on queue age and usable supply.

> **QNA:** Why not estimate capacity only from ride requests?
>
> Each ride needs relatively few durable state changes, but every online driver repeatedly updates location even when no ride is requested. Separating those workloads explains why the diagram has a dedicated Location Service and Driver Location Store.

## 3. Define Core Data Models and APIs

### Core models

The following fields illustrate the minimum state needed to implement the picture. Rider and driver profiles are supporting domain records; they do not require additional services in this HLD.

| Model | Essential fields |
| --- | --- |
| Rider | `rider_id`, authenticated account identity |
| Driver | `driver_id`, `authority_region`, status, `active_ride_id`, `pending_offer_id`, version |
| Fare | `fare_id`, `rider_id`, pickup, destination, distance, travel time, amount in minor currency units, currency, pricing version, `expires_at` |
| Ride | `ride_id`, `rider_id`, `fare_id`, pickup, destination, state, nullable `driver_id`, `current_offer_id`, `match_deadline`, version, timestamps |
| Offer | `offer_id`, `ride_id`, `driver_id`, status, `expires_at`, attempt number |
| Driver location | `driver_id`, longitude, latitude, server `received_at`, session/sequence, geographic cell |
| Match request | `event_id`, `ride_id`, authority region, `match_deadline` |
| Workflow | ID derived from `ride_id`, attempted candidates, current offer, timers, terminal outcome |

**State ownership:** the Ride Service owns fares, rides, driver assignment status, and offers in the Ride / Fare DB. The Location Service owns replaceable location state. The Ride Matching Service owns the durable orchestration of attempts; it asks the Ride Service to persist offer transitions. This internal persistence interaction is a supporting detail behind the diagram's ride-state and acceptance safeguards, not a second assignment authority.

```text
Ride lifecycle:
SEARCHING -> ASSIGNED -> IN_PROGRESS -> COMPLETED
SEARCHING -> NO_DRIVER
SEARCHING -> CANCELLED
ASSIGNED  -> CANCELLED  (release driver transactionally)

Offer lifecycle:
PENDING -> ACCEPTED | DECLINED | EXPIRED | CANCELLED

Driver assignment lifecycle:
AVAILABLE -> RESERVED -> BUSY -> AVAILABLE
RESERVED  -> AVAILABLE after decline/expiry/cancellation
```

`RESERVED` is durable pending-offer state; the Redis key is its short-lived coordination aid. A stale `RESERVED` row can be cleared only after checking and expiring its pending offer. A driver completing a ride becomes available in the same transaction that closes the active assignment. More complex in-trip cancellation rules are outside scope.

**Example records and keys:**

```text
Fare: fare_42, rider_7, INR 28500 minor units, expiry 10:05:00Z
Ride: ride_91, fare_42, SEARCHING, match deadline 10:01:00Z
Offer: offer_3, ride_91, driver_12, PENDING, expiry 10:00:18Z

GEO key:       geo:{blr-cell-17}:drivers
Freshness key: seen:{blr-cell-17}:drivers
Lease key:     reservation:driver_12
Lease value:   unique owner token for this offer attempt
Lease TTL:     10000 milliseconds
Workflow ID:   match:ride_91
```

**Storage choices:**

- **PostgreSQL regional primary:** durable quotes, ride state, driver status, and offer validation. Transactions coordinate the records that must agree. Read replicas may serve history; assignment decisions use the authority, not a lagging replica.
- **Redis GEO:** current positions and proximity lookup. A companion timestamp index supports freshness checks and cleanup. The geo member itself is not assumed to expire automatically after each ping.
- **Redis reservations:** temporary per-driver leases in a separate logical keyspace. They are not the durable record of an accepted ride.
- **Regional Match Queue:** choose SQS for this illustrative design; Kafka is the alternative shown in the image. Queue messages carry IDs, not the entire evolving ride state.
- **Temporal:** durable workflow history and timers. Its required service/persistence infrastructure is abstracted by the matching box in the source image.

Use server-generated deadlines and validate client coordinates as untrusted input. Device timestamps can help diagnose delayed GPS data but must not decide quote expiry or acceptance deadlines. Reject updates from old sessions or out-of-order sequences so an old ping does not overwrite a newer position. Quote retention, ride retention, and location-history retention are separate policies; this design stores only current locations in the hot path.

### Core APIs

These endpoints are one possible mapping of the function names in the diagram.

| API / function | Purpose |
| --- | --- |
| `POST /fares` → `getFareEstimate()` | Create a server-owned fare quote |
| `POST /rides` → `requestRide()` | Confirm a quote and create matching work |
| `GET /rides/{rideId}` | Supporting API for the rider to read current status |
| `POST /drivers/location` → `updateLocation()` | Update the authenticated driver's position |
| `PATCH /rides/{rideId}/offers/{offerId}` → `acceptOrDeclineRide()` | Submit the selected driver's decision |
| `loadRide()` / `saveRide()` | Internal Ride Service persistence operations |
| `enqueueMatchRequest()` | Internal publication to the Match Queue |
| `reserveDriver()` | Internal lease acquisition, followed by durable offer registration |
| `sendOffer()` / `sendPushNotification()` | Matching → Notification Service → Driver App |
| `onRideResponse()` | Ride Service → matching workflow decision signal |

**Fare request and response — illustrative:**

```json
{
  "pickup": { "lat": 12.9716, "lon": 77.5946 },
  "destination": { "lat": 12.9352, "lon": 77.6245 }
}
```

```json
{
  "fareId": "fare_42",
  "amountMinor": 28500,
  "currency": "INR",
  "estimatedTripSeconds": 1200,
  "expiresAt": "2026-11-04T10:05:00Z"
}
```

The rider submits `{"fareId":"fare_42"}` to request the ride, with an `Idempotency-Key` header. Return **202 Accepted** with `rideId`, `state: SEARCHING`, and a status URL. Store the key, rider identity, request fingerprint, and response durably: the same key and payload returns the same ride; reusing it with different input returns a conflict. An illustrative unique constraint on consumed `fare_id` also prevents two rides from one quote.

Driver responses contain `{"decision":"accept"}` or `{"decision":"decline"}`. Identity comes from the authenticated session. The service verifies that this driver owns the offer. An accepted decision returns the committed ride and pickup details; a decline acknowledges that decision without promising assignment.

**Error behavior:** invalid coordinates → `400`; missing/invalid authentication → `401`; wrong offer owner → `403`; expired quote, superseded offer, or assignment conflict → `409`; rate limit → `429`; unavailable assignment dependency → `503`. Retrying a successfully accepted offer returns the existing result without assigning again. A conflicting second decision is rejected. Exposing rider status through polling is a supporting API choice because the image does not specify a rider notification channel.

> **Interviewer:** Why accept a fare ID instead of a price in the ride request?
>
> **Candidate:** The server must enforce the quoted price, ownership, route, and expiry. Looking up a stored quote prevents a modified client from requesting a ride at an invented fare. Store money as integer minor units with a currency so arithmetic is unambiguous.

## 4. High-Level Design and Component Details

### 4.1 Build the design from the base diagram

Start with **Rider App / Driver App ↔ API Gateway + Load Balancer ↔ Ride Service**. The Ride Service obtains route information from the Mapping API and stores fare/ride state in PostgreSQL. Confirmed requests go through the regional Match Queue to the Ride Matching Service. Independently, the Driver App sends GPS updates through the gateway to the Location Service and Redis GEO store.

Matching reads candidates, reserves a driver, and asks the Notification Service to deliver an offer. Driver decisions return through the gateway to the Ride Service, which signals the workflow. Blue arrows in the source are request/response, green arrows are location data, orange arrows are queued work, and purple arrows are offers/decisions. The Mermaid labels preserve these distinctions without relying on color.

```mermaid
flowchart LR
    RA["Rider App"] <-->|"Quote / confirm / response"| GW["API Gateway + Load Balancer"]
    DA["Driver App"] <-->|"GPS / decision / response"| GW

    subgraph REGION["One geographic region - repeated per region"]
        RS["Ride Service"]
        MAP["Mapping API - route / travel time"]
        DB[("Ride / Fare DB - PostgreSQL primary")]
        Q["Match Queue - SQS or Kafka"]
        M["Ride Matching Service - Temporal timers and retries"]
        LOCK[("Driver Reservation - Redis 10-second lease")]
        LS["Location Service"]
        GEO[("Driver Location Store - Redis GEO + timestamp index")]
        RS <-->|"Route / travel time"| MAP
        RS <-->|"loadRide / saveRide"| DB
        RS -->|"enqueueMatchRequest - queued work"| Q
        Q -->|"Consume match request"| M
        RS -.->|"onRideResponse - decision"| M
        M <-->|"reserveDriver - owner token"| LOCK
        GEO -->|"GEOSEARCH results"| M
        LS -->|"GEOADD + freshness"| GEO
    end

    GW <-->|"getFareEstimate / requestRide / acceptOrDeclineRide"| RS
    GW -->|"updateLocation - GPS data"| LS
    M -.->|"sendOffer"| N["Notification Service - APNs / FCM"]
    N -.->|"sendPushNotification"| DA
```

The source places the Mapping API inside the regional boundary; that represents its use by the regional Ride Service, not ownership of an external mapping provider. Responses and proximity queries are simplified by the labeled arrows. Offer registration and atomic assignment use the Ride Service's existing DB connection; their internal calls are explained below rather than adding a new direct matching-to-database path.

| Component | What it does |
| --- | --- |
| Rider App | Requests a quote, confirms it, and observes ride state |
| Driver App | Sends adaptive GPS pings, accepts/declines offers, and navigates to pickup |
| API Gateway + Load Balancer | Authenticates, rate limits, routes by operation/region, and distributes traffic to healthy instances |
| Mapping API | Supplies route distance and travel time for fare estimation |
| Ride Service | Owns quotes, ride lifecycle, response validation, and transactional assignment |
| Ride / Fare DB | Stores rides, fares, driver status, and supporting offer records at the regional authority |
| Match Queue | Buffers confirmed requests and allows reliable consumer retry |
| Ride Matching Service | Ranks candidates, reserves a driver, and runs durable offer attempts |
| Driver Reservation | Limits conflicting attempts with an owner-token Redis lease |
| Location Service | Validates GPS input and updates current position/freshness |
| Driver Location Store | Answers proximity queries and removes stale drivers |
| Notification Service | Delivers offers through APNs / FCM; delivery is not acceptance |

### 4.2 Complete request flow — match the diagram's steps

The bottom of the image groups the request into **three stages**. The workflow panel expands matching into **five steps**. GPS updates run continuously alongside both sequences.

**Stage 1 — Estimate → confirm. Fare ID → ride ID → enqueue.**

1. The Rider App sends pickup and destination through the gateway. The gateway authenticates and routes `getFareEstimate()` to the Ride Service.
2. The Ride Service calls the Mapping API for route/travel time, applies an illustrative pricing rule, and stores the fare. It returns the fare ID, estimated amount, and expiry. For example, an assumed base ₹50 + ₹12/km × 10 km + ₹2/min × 20 minutes gives ₹210 before any additional adjustments. This arithmetic example is independent of the ₹285 API example.
3. The rider confirms the fare ID. The Ride Service validates ownership and expiry, then atomically stores a `SEARCHING` ride and pending publication intent. Return the ride ID after durable commit.
4. Publish `enqueueMatchRequest()` to the regional Match Queue. The reliable publication mechanism is described in Section 4.6; a database commit followed by an unprotected enqueue is insufficient.

**Parallel location path — Driver App → gateway → Location Service → Driver Location Store.**

The driver reports coordinates with an update sequence. The Location Service validates them, records server receipt time, and updates the geographic and timestamp indexes. The matcher reads these fresh positions through `GEOSEARCH`; it does not query every driver or ask each app for its location at match time.

**Stage 2 — Search → reserve → notify. Wait for the selected driver.**

The Ride Matching Service consumes a request and starts or resumes `match:{rideId}`. The workflow uses the numbered sequence in the image:

1. **Find candidates:** query nearby cells, filter stale/offline/busy drivers, and rank the remaining candidates. Expand the radius within bounded limits if supply is low.
2. **Reserve one driver:** acquire the driver's Redis lease with `SET ... NX PX 10000`. Register a pending offer durably through the Ride Service, checking that the ride is still searching and the driver is eligible. If another offer/assignment wins, release this lease safely and try another driver.
3. **Send offer:** call `sendOffer()` on the Notification Service. It calls `sendPushNotification()` through APNs / FCM. Include the offer ID and server deadline so the app can display the remaining time.
4. **Wait up to 10 seconds:** use a durable workflow timer until the offer's absolute expiry, which must be no later than the reservation's safe validity window or overall matching deadline. Notification latency consumes this window; it does not start a fresh ten seconds when the phone receives the push.
5. **Accept or try next:** process a valid acceptance, or close a declined/expired offer and continue with another candidate. Stop on committed acceptance, cancellation, exhausted policy, or the overall deadline.

**Stage 3 — Accept → assign. Return pickup details.**

The Driver App calls `acceptOrDeclineRide()` through the gateway. The Ride Service checks offer identity, ownership, state, and deadline. For acceptance, it atomically updates the ride, driver, and offer. Only after the commit does it return pickup details and signal `onRideResponse()` to the matching workflow. If the signal is delayed, the workflow rechecks durable state and stops when it sees assignment. For decline, it records the decline and signals the workflow to continue.

The app must not navigate as an assigned driver merely because it sent an acceptance request. If the response is lost, retry or read the ride to discover the committed outcome.

### 4.3 Fresh locations and fast proximity lookup

**Start with the interview question: “How do we find available drivers within 3 km without scanning every online driver?”** Storing latitude and longitude is straightforward; efficiently searching two-dimensional space is the real problem. Explain the index first, then choose the store based on update frequency, query needs, and durability.

#### 4.3.1 Geohashing — turn a location into a searchable cell

A geohash repeatedly divides latitude/longitude ranges and encodes the resulting cell. Longer prefixes represent smaller cells. Shared prefixes identify a common area, but nearby points across a cell boundary may have different prefixes.

For a custom geohash-based lookup, store driver IDs by cell, search every cell intersecting the radius, and filter candidates by actual geographic distance. Searching only the rider's cell misses drivers across its edge. Smaller cells reduce candidates per cell but increase fan-out and membership changes as drivers move.

**Redis GEO already provides this mechanism:** it interleaves coordinate bits into a 52-bit geohash score stored in a sorted set. `GEOSEARCH` searches candidate areas and filters by the requested shape. The application need not maintain string-geohash buckets inside each GEO key. See [Redis GEO internals](https://redis.io/docs/latest/commands/geoadd/#how-it-works).

> **Interviewer:** Is searching the same geohash prefix enough?
>
> **Candidate:** No. A driver 50 metres away across a cell boundary can have a different prefix. Search intersecting neighboring cells, then check distance and freshness. A prefix identifies an area; it does not guarantee that two drivers are equally near the rider.

#### 4.3.2 Quadtree — divide dense areas more finely

A region quadtree starts with a bounding area and recursively splits it into four quadrants. In an illustrative implementation, split a leaf when it holds more than 100 drivers, subject to a maximum depth or minimum cell size. Busy areas develop smaller leaves; sparse areas remain coarser. The threshold is a design assumption.

```text
City bounding area
├── North-west: sparse, keep as one leaf
├── North-east: crowded, split into four smaller quadrants
├── South-west: sparse, keep as one leaf
└── South-east: crowded, split again where needed
```

To answer “within 3 km,” traverse only nodes whose bounds intersect the search circle, then calculate distance for drivers in the matching leaves. A driver moving between leaves must be removed from the old leaf and inserted into the new one. Splits, merges, concurrent updates, and recovery become implementation concerns.

**Interview trade-off:** adaptive subdivision handles uneven density, but building a shared, durable, concurrently updated tree requires more work than drawing a tree in memory. Do not promise every query is `O(log N)`: broad searches and dense results can still visit many nodes and return many drivers. PostgreSQL's [SP-GiST documentation](https://www.postgresql.org/docs/current/spgist.html) describes support for partitioned search-tree structures, including quadtrees.

#### 4.3.3 PostgreSQL + PostGIS — an indexed database alternative

**PostGIS is a PostgreSQL extension for spatial types and queries; a quadtree is an indexing structure.** They are related options to discuss, not interchangeable terms. A common PostGIS setup uses an R-tree-style spatial index through **GiST**. **SP-GiST** supports other spatial partitioning approaches; the operator class determines the structure. See the [PostGIS spatial-index guide](https://postgis.net/docs/using_postgis_dbmanagement.html#build-indexes).

For a simpler deployment, keep current driver points in PostgreSQL and use a spatial index for radius searches. This is an **alternative to the diagram's Redis location store**, not an additional required write destination for every GPS ping.

```sql
-- Illustrative alternative schema; not part of the selected Redis path.
CREATE EXTENSION IF NOT EXISTS postgis;

CREATE TABLE driver_locations (
    driver_id BIGINT PRIMARY KEY,
    position geography(Point, 4326) NOT NULL,
    last_seen TIMESTAMPTZ NOT NULL
);

CREATE INDEX driver_locations_position_idx
    ON driver_locations USING GIST (position);

-- Longitude first; 4326 identifies WGS 84 coordinates.
SELECT driver_id
FROM driver_locations
WHERE last_seen >= CURRENT_TIMESTAMP - INTERVAL '30 seconds'
  AND ST_DWithin(
      position,
      ST_SetSRID(ST_MakePoint(77.6000, 12.9700), 4326)::geography,
      3000
  );
```

With `geography`, `ST_DWithin` takes the distance in **metres** and can use an available spatial index to narrow candidates. `geometry` distances instead use the coordinate system's units; unprojected longitude/latitude degrees must not be treated as metres. See the [PostGIS distance-query reference](https://postgis.net/docs/ST_DWithin.html). The result is a radius candidate set, not a nearest-first list or proof of driver availability; check authoritative driver status before offering.

> **Interviewer:** Why not just add a B-tree index on `(latitude, longitude)`?
>
> **Candidate:** A composite B-tree orders coordinates lexicographically. It can help with some bounding-range predicates, but it does not directly organize circular proximity searches in two dimensions. I would use a spatial index to narrow the candidates, then evaluate the distance predicate.

#### 4.3.4 Choose the approach and explain the pictured Redis path

| Approach | How to explain it in an interview | Main trade-off |
| --- | --- | --- |
| Custom geohash buckets | Encode cells, query neighboring cells, filter distances | Simple cell routing; precision and boundary handling require care |
| Custom quadtree | Recursively subdivide crowded areas and prune non-intersecting nodes | Adapts to density; moving drivers and concurrent tree maintenance add complexity |
| PostgreSQL + PostGIS | Store spatial points and use indexed distance queries | Useful for SQL joins and durable spatial data; benchmark write/index maintenance under GPS load |
| Redis GEO — selected here | Update current positions and query nearby candidates in memory | Fits replaceable hot state; requires sharding, freshness cleanup, and separate durable assignment |

> **Interviewer:** What would you choose for this system?
>
> **Candidate:** I would start with PostGIS at modest scale if it meets the workload. Here, our estimate is 200,000 GPS updates/sec on average across regions, and current positions are replaceable. I would keep the diagram's geographically sharded Redis GEO store, benchmark it, and use PostgreSQL for durable assignment. This is a workload decision, not a claim that PostgreSQL cannot handle spatial data.

**Two levels of partitioning matter:** application cells such as `blr-cell-17` distribute GEO keys across shards; Redis's internal geohash index searches positions within each key. They need not have the same cell boundaries. Neither geohashing nor a quadtree automatically distributes data across machines.

Each cell's geo index contains driver IDs and their latest positions. A supporting timestamp sorted set tracks last receipt time. Redis accepts longitude before latitude in the commands below; reversing them is a common mistake.

```text
GEOADD geo:{blr-cell-17}:drivers 77.5946 12.9716 driver_12
ZADD seen:{blr-cell-17}:drivers <server_received_timestamp> driver_12

GEOSEARCH geo:{blr-cell-17}:drivers
  FROMLONLAT 77.6000 12.9700
  BYRADIUS 3 KM ASC COUNT 50 WITHDIST
```

`GEOSEARCH` supports radius or box queries and distance ordering; see the [Redis command reference](https://redis.io/docs/latest/commands/geosearch/). These distances are geographic distance, not road travel time. The pictured matching path uses proximity ranking; road-ETA ranking would be an optional extension requiring additional mapping calls and a latency/cost budget.

Search all cells intersecting the radius, including neighboring shards at a boundary. Merge and deduplicate results by driver ID, then check freshness and eligibility. **Illustrative search policy:** try 1 km, then 3 km, then 5 km, with bounded result counts and the same overall deadline. These radii are assumptions, not labels from the diagram. Capping candidates controls work but may miss a better available driver beyond the cap.

**Freshness and cleanup:** remove drivers whose latest timestamp exceeds the configured threshold from both indexes. Make the timestamp check and removal conditional/atomic within the cell so cleanup cannot remove a newly refreshed driver. Reads still reject stale candidates while cleanup is catching up. Co-locating cell keys with the same Redis hash tag supports coordinated per-cell updates; it does not make updates across different cells atomic.

On a cell crossing, insert the new location and remove the old membership. Temporary duplicate membership is acceptable if searches deduplicate and validate the driver's latest session/version. Periodic cleanup removes abandoned entries. Treat apparent availability in the geo index as a hint; the durable driver record makes the final decision.

**Adaptive pings:** report faster while moving or approaching pickup, slower while stationary, and send a prompt update on status changes. Keep a maximum heartbeat interval compatible with stale-driver exclusion. GPS validation can reject impossible coordinates and suspicious jumps, but it does not prove the driver's physical location.

> **QNA:** Does losing the GEO store lose active rides?
>
> No. Positions can be rebuilt as drivers report again, while assignments remain in PostgreSQL. Recovery is gradual: disconnected drivers may never report, and rebuilding a large index needs capacity. Keep stale/unverified drivers out of matching during recovery.

### 4.4 Driver reservations and sequential offers

The diagram's reservation command is:

```text
SET reservation:driver_12 <unique-owner-token> NX PX 10000
```

`NX` acquires only an absent key, and `PX 10000` sets a ten-second expiry. Release with an atomic compare-token-and-delete operation; a delayed worker must not delete a successor's lease. These ownership and bounded-validity rules follow the [Redis locking guidance](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/).

**The lease reduces contention; durable offer state controls eligibility.** After acquiring it, register an offer under database locks on the ride and driver. Verify the ride has no current pending offer and the driver has no live pending offer or active assignment. Store the offer ID in both records before notification. If a previous pending offer has expired, close it transactionally before replacing it. These checks preserve one live offer per driver and per ride even if a Redis failover loses a lease.

Use a conservative remaining-lease budget to set the offer deadline, allowing for acquisition time and clock uncertainty. Do not notify if registration consumed that budget. Deadline comparisons use server authority; client clock time never extends validity. Redis and PostgreSQL are not one atomic transaction, so expiry can still cause redundant attempts, which durable validation must reject safely.

**Worked example:**

```text
00s: ride_A reserves driver_12, registers offer_A, sends notification.
01s: ride_B cannot reserve driver_12, so it tries driver_13.
04s: driver_12 declines; offer_A closes; release only offer_A's lease.
05s: ride_A reserves driver_14 and sends offer_A2.
08s: driver_14 accepts; DB commits the assignment; matching stops.
12s: a duplicate notification for offer_A arrives; it cannot be accepted.
```

Only one candidate is actively offered a given ride. Trying candidates in parallel might reduce latency but requires a different product contract and explicit loser cancellation; it is not the pictured workflow. The ten-second window is an upper bound per attempt, not an unconditional sleep before handling an early decline.

### 4.5 Acceptance safeguards — why TTL locks alone are insufficient

Consider worker A pausing beyond ten seconds. Its Redis lease expires and another attempt starts. If A resumes and writes an assignment without validating durable state, it could act on an obsolete offer. Checking Redis and then writing PostgreSQL still leaves a race between those operations.

**Make the regional database transaction the assignment boundary.** The following is illustrative transaction logic, not application code:

```text
BEGIN
  Lock the ride, driver, and offer rows in a consistent order.
  If this exact acceptance was already committed, return its saved result.

  Require authenticated driver == offer.driver_id.
  Require ride.state == SEARCHING and ride.current_offer_id == offer.id.
  Require offer.status == PENDING and driver.pending_offer_id == offer.id.
  Require current authoritative time < offer.expires_at and ride.match_deadline.
  Require driver has no active ride.

  Mark offer ACCEPTED.
  Set ride ASSIGNED with this driver; clear its current offer pointer.
  Set driver BUSY with this ride; clear its pending offer pointer.
COMMIT
```

Sample **database backstops** are a partial unique index on `rides(driver_id)` for active states (`ASSIGNED`, `IN_PROGRESS`), and a partial unique index on `offers(driver_id)` for `PENDING` offers. A corresponding pending-offer index by `ride_id` prevents two live offers for one ride. PostgreSQL supports uniqueness over a subset of rows using [partial unique indexes](https://www.postgresql.org/docs/current/ddl-constraints.html). Expired offers must be explicitly transitioned out of `PENDING`; do not use a moving `now()` predicate to make index membership expire automatically.

Acceptance, timeout, cancellation, and decline all serialize through the same durable rows. Recheck the deadline after acquiring locks using an actual current server-time reading, rather than a timestamp captured before a long lock wait. At the deadline boundary, the first valid serialized transition wins; acceptance eligibility is evaluated during that transaction. A transaction that passed the deadline check can finish committing slightly later. If acknowledgement must arrive before a strict wall-clock cutoff, use an earlier acceptance cutoff and budget for commit latency.

Release the matching lease after durable completion using its owner token. Once assigned, the driver's `BUSY` state and database invariant protect the entire trip; a ten-second Redis key is not held for the trip duration.

> **Interviewer:** A lease disappears during Redis failover. Can two rides now get the same driver?
>
> **Candidate:** They may contend for that driver, but both must pass the same database checks. Pending-offer guards reject conflicting offers, and the assignment transaction plus active-driver uniqueness rejects conflicting assignments. If the assignment database is unavailable, we cannot safely complete the assignment.

### 4.6 Durable queue handoff, timers, and retries

**Close the ride-creation/enqueue gap.** Suppose the Ride Service commits a ride and crashes before publishing its message. A durable queue alone does not recover work that never reached it. As a supporting implementation detail, store an outbox row in the same PostgreSQL transaction as ride creation. A retrying publisher within the Ride Service sends pending rows to the regional queue and marks them published. If publication succeeds but marking fails, it may send again; deduplicate downstream. This does not introduce another primary service into the source architecture.

**Queue and workflow have different jobs:** SQS buffers incoming match requests; Temporal tracks the progress of each ride's search and its timers. A consumer starts the workflow with a stable `match:{rideId}` ID and acknowledges the queue message only after durable workflow start is confirmed. If the start response is ambiguous, retry with that ID. Duplicate starts must attach to or recognize the existing workflow; terminal rides must not restart matching.

Temporal resumes workflow progress from recorded history after failures; see its [workflow execution documentation](https://docs.temporal.io/workflow-execution). Put network calls and mutations in retryable activities, and make their effects idempotent. Replay and retries do not make an external push or database write execute exactly once.

For each attempt, preserve `offer_id`, absolute expiry, attempted drivers, and overall deadline. Wait for a decision or durable timeout. On resume, read authoritative ride/offer state before retrying side effects. For example, a notification activity may send successfully and crash before recording completion; retry the same offer ID, and let the app deduplicate its display. Before resending, confirm that the offer is still pending and unexpired.

The Ride Service commits acceptance before signaling `onRideResponse()`. Persist a pending signal intent with the decision, or let the workflow reconcile on timeout, so a crash after commit does not leave it trying another driver blindly. Repeated signals are harmless because they refer to the same offer and current state is checked. A timer that wakes after assignment observes `ASSIGNED` and stops; it never reopens the ride.

**Queue age counts against the deadline.** A message consumed after its deadline should mark a still-searching ride `NO_DRIVER`, not send a stale offer. Bound activity retries by the same deadline. Retryable infrastructure failure and a driver declining are different events: the former uses controlled backoff; the latter advances the candidate list immediately. After exhausted infrastructure retries, reconcile durable state and report an explicit operational failure rather than claiming that no drivers existed.

> **QNA:** Why use durable timers instead of sleeping in a matching worker?
>
> A process-local sleep disappears on a crash and occupies resources if implemented as a blocked thread. A durable timer survives worker restarts. Database deadline checks still enforce expiry if timer processing is delayed, so late execution cannot turn an expired offer into a valid assignment.

### 4.7 Geographic partitioning and regional authority

Use geographic cells to keep searches local. Ordinary Redis Cluster hashing distributes keys, but one giant city-wide GEO key still lives on one shard. Split dense areas into smaller cells; a search fans out only to intersecting cells and merges bounded candidate sets. This reduces hot-key pressure at the cost of query fan-out and cell-crossing maintenance.

Keep **location partitioning** separate from **assignment ownership**. A driver's current position may appear in a neighboring cell, but all offers and assignments for that driver still go to one authority. Within the interview model, each region's PostgreSQL primary holds its participating rides and drivers, so assignment is a local transaction. When adding database shards, co-locate the relevant records or design explicit cross-shard coordination; simply sharding rides by arbitrary ID would break this assumption.

At regional borders, query neighbors for discovery but assign through the driver's authority. An illustrative policy is to transfer a driver to another region only while idle, first fencing the old authority and then activating the new one. If the handoff is uncertain, temporarily exclude the driver. Two regional primaries must never independently treat the same driver as available.

## 5. Address Scale, Failures, and Trade-offs

| Concern | Simple approach | Trade-off |
| --- | --- | --- |
| High GPS write volume | Adaptive pings, latest-position replacement, geographic Redis shards | Reduced frequency lowers freshness; cell boundaries need reconciliation |
| Venue hotspot | Smaller cells, bounded candidate scans, admission control, regional worker scaling | Queueing does not create supply or guarantee the matching deadline |
| Queue redelivery | Stable workflow IDs and idempotent state transitions | At-least-once delivery requires persistent deduplication |
| Worker crash | Durable workflow history and timers | External effects can repeat; workflow infrastructure must remain healthy |
| Redis location outage | Exclude unverifiable candidates and rebuild from fresh pings | New matching temporarily loses coverage |
| Redis reservation outage | Pause new offers with bounded retry; use durable guards on resumed work | Availability is reduced while avoiding uncontrolled contention |
| Mapping outage | Short timeout; reuse only a valid existing quote where appropriate | New estimates may return `503`; no fabricated travel time |
| Database outage | Stop new assignments; retry reads/writes through the authority | Strong assignment consistency sacrifices availability |
| Push delay or duplication | Include offer ID/deadline; deduplicate and revalidate server-side | Some valid offers never reach drivers in time |
| Region failure | Promote one fenced authority under a tested recovery procedure | Async replication can lose acknowledged state; safe failover needs a defined durability policy |

**A crash after acceptance commit:** the driver might see a timeout even though the ride is assigned. A retried acceptance returns the existing assignment. The matching workflow checks the committed ride before any new offer, preventing a lost response from becoming a second assignment.

**An old lease owner resumes:** compare-owner deletion protects a newer Redis lease. Durable current-offer checks reject the old response even if its notification arrives much later. These controls address separate races; neither substitutes for the other.

**Failover and durability:** replicas in different availability zones improve resilience, but asynchronous replicas may lack a recent assignment. Promoting one and accepting new assignments can violate promises already made to drivers unless recovery reconciles those records. For stricter guarantees, use a commit policy and failover process that preserve acknowledged assignments, fence the old primary, and accept the latency/availability cost. The diagram's phrase “regional primary” is not itself a no-data-loss guarantee.

**Abuse and privacy:** gateway limits protect expensive fare lookups and excessive GPS submissions. Authorize every ride/offer read and mutation against the authenticated identity. Avoid logging precise location unnecessarily, and limit retention/access to location data. These are supporting controls, not additional primary-path components.

> **Interviewer:** Can the system stay fully available during a regional network partition and still guarantee no double booking?
>
> **Candidate:** Only the side with the assignment authority may continue assigning. An isolated side must wait or fail. Allowing both sides to independently assign the same drivers abandons the invariant. Availability of location reads does not establish availability of safe assignment writes.

**Monitor the user outcome and the coordination boundaries:**

- Quote latency and Mapping API error/timeout rate.
- Ride-request acknowledgement latency, outbox age, publish failures, and oldest queue-message age.
- Time to first offer, time to assignment, matching deadline failures, and no-driver outcomes by geographic cell.
- Location age, out-of-order update rate, stale-driver exclusions, GEO query latency, and Redis memory per shard.
- Lease acquisition conflicts, pending offers past expiry, rejected late acceptances, and database uniqueness conflicts.
- Workflow activity retry rate, delayed timers, failed workflows, and signal-delivery backlog.
- Push delivery failures where observable, acceptance rate, and duplicate offer displays reported by clients.

Alert separately on supply shortages and infrastructure failures: both can reduce successful matching, but scaling workers helps only one of them.

## Proximity Discovery vs Authoritative Assignment

| Area | Proximity discovery | Authoritative assignment |
| --- | --- | --- |
| Question | Who appears nearby and eligible? | Who owns this ride and driver now? |
| Main store | Redis GEO plus freshness metadata | PostgreSQL regional primary |
| Tolerable staleness | A short delay is acceptable if candidates are revalidated | Stale ownership decisions are unsafe |
| Data lifetime | Replaceable latest positions | Durable ride and assignment lifecycle |
| Coordination | Local searches, cell fan-out, deduplication | Row coordination, guarded transitions, uniqueness |
| Failure behavior | Rebuild from pings and temporarily reduce coverage | Pause assignment when authority cannot be established |

For example, Redis may return driver_12 as nearby even though they accepted another ride a moment earlier. That is an acceptable discovery error if offer registration or assignment rejects the now-busy driver and the workflow tries another candidate. It becomes a correctness failure only if the system treats the search result as permission to assign.

## Summary

Use the **Ride Service and regional PostgreSQL primary** for quotes, ride state, and safe assignment. Feed **adaptive GPS updates into Redis GEO**, search nearby geographic shards, and reserve one driver with a **10-second owner-token lease** before sending an offer through the **Notification Service**. A **regional Match Queue and Temporal workflow** absorb bursts and recover retries. Validate offer identity and deadlines, serialize competing transitions, and commit ride plus driver together; temporary Redis state never replaces durable assignment authority.

**Recall order:** Clarify → Requirements → Estimate → Models/APIs → Quote and request flow → Location search → Reserve and notify → Validate and assign → Durable recovery → Scale and failures → Summarize.
