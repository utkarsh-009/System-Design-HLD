![Ticketmaster / BookMyShow High-Level Design](BookMyShow.png)

# Ticketmaster / BookMyShow

A ticket-booking platform lets people discover a show, choose seats, and pay before a temporary reservation expires. The difficult part is coordinating many buyers competing for the same small inventory: a fast seat map improves the experience, but only an authoritative transaction can decide who owns a seat.

This document follows the local architecture image. The supporting interview reference is [Hello Interview's Ticketmaster breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster), particularly its separation of discovery from booking, temporary reservations, and controlled admission during popular sales. Schemas, traffic estimates, API payloads, and recovery details below are illustrative design choices rather than additional facts supplied by the image.

## 1. Problem Clarification and Requirements

### Clarification questions asked by the candidate

1. **Are we booking a movie title, an event, or a particular performance?**

   Inventory belongs to a scheduled performance at a venue. Two screenings of the same movie have different inventory even when both contain seat A12. In this design, `eventId` identifies one scheduled show; a movie or tour with multiple performances would have a separate catalog grouping, outside the core model.

2. **Do buyers select exact seats or only a ticket quantity?**

   The diagram shows an interactive seat map and one hold key per show/seat. Assume assigned seating and up to six seats per booking. A selection is all-or-nothing: if A12 is available but A13 is already held, do not leave the buyer with an unintended single-seat reservation. General-admission inventory would instead require atomic quantity accounting.

3. **Does selecting seats guarantee that they remain available during checkout?**

   A successful reservation holds the whole selection for **10 minutes**, as specified in the image. Merely viewing or clicking a seat does not establish ownership. The server returns a booking ID and expiry only after the reservation succeeds. A browser countdown is a display of the server deadline, not an authority that can extend it.

4. **What happens when millions of people arrive for one sale?**

   Enable the diagram's **Waiting Room for peak sales only**. Buyers join before entering seat selection, receive queue-position updates, and obtain an admitted session before requesting a hold. Ordinary sales use the direct Gateway-to-Booking-Service path. Queue admission gives permission to try booking; it does not reserve inventory or guarantee tickets.

5. **Which responses may be stale?**

   Search results and public event descriptions may lag catalog changes briefly. A seat map is a recent snapshot and may also become stale between display and selection. Reservations and final sales must validate authoritative state. A sold seat must never be sold again, regardless of what a cache shows.

6. **When is the booking actually confirmed?**

   Creating a Stripe PaymentIntent starts payment; it does not confirm the booking. A verified successful-payment webhook triggers a PostgreSQL transaction that sells all selected tickets and confirms the booking together. If payment succeeds after ownership is lost or the deadline passes, record a refund requirement instead of taking another buyer's seats.

7. **What deployment and performance targets should we assume?**

   Assume a single write region per show, with services and database replicas across availability zones. Illustrative targets are p95 under 500 ms for discovery, p95 under 300 ms for admitted reservation requests, and 99.9% monthly availability for browsing. Payment authentication, time spent in the queue, and webhook delivery time are separate from API latency. These are design targets requiring measurement.

8. **What is outside this interview's scope?**

   Organizer onboarding, event-editing interfaces, resale, dynamic pricing, customer-initiated cancellations, recommendations, and ticket scanning are outside the core flow. Catalog edits still need to propagate into search because the diagram explicitly includes CDC. Refunds caused by failed fulfillment remain in scope because otherwise payment failures leave the purchase unresolved.

**Clarified problem statement:** Design a platform for discovering scheduled shows, viewing seat availability, reserving an entire seat selection for 10 minutes, and completing payment through Stripe. Use the diagram's CDN, Gateway, Search Service, Event Service, Booking Service, Elasticsearch, Redis stores, and PostgreSQL. Enable the Waiting Room only during peak sales. Favor available discovery responses and enforce one confirmed owner per show/seat, with durable recovery when payment and booking outcomes differ.

### Functional requirements — what it does

- **Browse and search:** find shows using keywords and date filters; load matching event summaries.
- **View an event:** return event, venue, performer, and seat-map information.
- **Reserve seats:** validate availability and acquire a 10-minute reservation for the complete selection.
- **Start checkout:** create or reuse a Stripe PaymentIntent associated with a pending booking.
- **Confirm payment and booking:** verify payment notifications and commit all ticket sales with the booking confirmation.
- **Manage peak admission:** optionally queue buyers, publish their position over SSE or WebSocket, and validate admission before issuing holds.
- **Handle abandonment and retries:** expire unused holds, release partial acquisitions, make retries safe, and void or refund payments that cannot be fulfilled.

### Non-functional requirements — how well it works

- **Correct inventory:** at most one confirmed booking owns `(eventId, seatId)`; multi-seat confirmation is atomic.
- **Durable outcomes:** confirmed sales and payment-recovery obligations survive service restarts. A lost cache entry cannot undo a sale.
- **Responsive discovery:** meet the assumed latency target through edge caching, event caching, indexed search, and bounded result pages.
- **Bounded booking load:** admission protects the shared inventory store during a concentrated sale. Adding application instances alone does not increase the number of seats.
- **Explicit consistency:** search is eventually consistent; inventory ownership is enforced on the PostgreSQL writer. Redis holds improve coordination but do not replace the database sale guard.
- **Recoverable payment:** duplicate or delayed notifications must not create extra sales or repeated refunds. No atomic transaction spans Stripe, Redis, and PostgreSQL.

## 2. Back-of-the-Envelope Estimation / Traffic Estimation

**Assumptions:** 5 million daily active users, 20 discovery requests per user per day, 500,000 completed bookings per day, two seats per completed booking, and a 20× peak-to-average factor for ordinary traffic. Count three durable state transactions per completed booking as a lower-bound sizing approximation: reservation, payment association, and confirmation. Abandoned attempts, retries, and reconciliation add work.

| Estimate | Calculation | Result |
| --- | --- | --- |
| Daily discovery requests | 5M × 20 | 100M/day |
| Average discovery throughput | 100M / 86,400 | ~1,157 requests/sec |
| Ordinary peak discovery throughput | 1,157.4 × 20 | ~23,148 requests/sec |
| Average completed bookings | 500,000 / 86,400 | ~5.79 bookings/sec |
| Ordinary peak completed bookings | 5.787 × 20 | ~116 bookings/sec |
| Baseline durable state transactions | 500,000 × 3 / 86,400 | ~17.36 transactions/sec average; ~347/sec at 20× peak |
| Peak discovery response bandwidth | 23,148 × assumed 5 KB | ~116 MB/sec before compression and edge hits |
| Logical records associated with one day's sales | 500K bookings × 1 KB + 1M tickets × 200 bytes | ~700 MB |
| Logical records associated with one year's sales | 700 MB × 365 | ~255.5 GB |

The storage estimate covers booking records and sold-ticket records only. Ticket rows are created when a show's inventory is initialized, so selling them updates existing rows; this is a retained-data footprint, not an estimate of bytes newly inserted each day. It excludes unsold inventory, catalog data, indexes, transaction logs, payment-event records, replicas, and backups. One full replica roughly doubles these logical bytes; actual disk capacity must include the other costs. Decimal units are used: 1 KB = 1,000 bytes and 1 GB = 1 billion bytes.

**A sale-day hotspot is a separate workload.** Assume one 50,000-seat show attracts 1 million queued sessions. Admit at most 6,000 active checkout sessions, with an assumed average session residence of 120 seconds:

| Sale-day estimate | Calculation | Result |
| --- | --- | --- |
| Steady admission rate | 6,000 / 120 seconds | ~50 sessions/sec |
| Seat-reservation rate at two seats/session | 50 × 2 | ~100 seats/sec |
| Maximum held seats at two seats/session | 6,000 × 2 | 12,000 seats |
| Logical hold-key memory at 200 bytes/key | 12,000 × 200 | ~2.4 MB |
| Logical queue state at 200 bytes/session | 1M × 200 | ~200 MB |
| Queue-update traffic every 15 seconds | 1M / 15 | ~66,667 messages/sec |

These are sizing hypotheses, not guaranteed capacities. Redis overhead, ownership metadata, availability indexes, and replicas increase memory. The 6,000-session cap bounds sessions, not seats: at the six-seat booking limit the upper bound is 36,000 held seats. At a full 600-second residence time, that same session cap permits only 10 admissions/sec. Admission must respond to actual database latency, contention, and active holds.

The queue-update estimate explains why admission alone does not solve every scaling problem. Compute positions in batches and spread updates over time; do not perform a costly rank calculation for every connected client every second. Keep reconnects bounded and reuse session identity.

> **QNA:** Why not provision the booking database for every person waiting?
>
> A million interested buyers are not a million useful concurrent inventory transactions. The Waiting Room lets discovery and queue connections scale separately while admitted sessions compete for a bounded amount of inventory. It trades immediate access for a system that remains usable during a sale.

## 3. Define Core Data Models and APIs

### Core models

The following fields are supporting implementation choices. The image names the main PostgreSQL entities but does not prescribe their schema.

| Model | Essential fields |
| --- | --- |
| Event / scheduled show | `event_id`, title, start time, `venue_id`, performer references, sale state, catalog version |
| Venue | `venue_id`, name, address, seat-map version |
| Seat | `venue_id`, `seat_id`, section, row, number, display coordinates |
| Performer | `performer_id`, name, description |
| Ticket / show-seat inventory | `(event_id, seat_id)`, price in minor currency units, currency, `sold_booking_id`, reservation owner token, reservation expiry |
| Booking | `booking_id`, `user_id`, `event_id`, status, amount, currency, owner token, expiry, `payment_intent_id`, request idempotency key |
| BookingItem | `booking_id`, `(event_id, seat_id)`, agreed unit price |
| Payment receipt / recovery record | provider event ID, PaymentIntent ID, booking ID, processing outcome, refund state, retry time |
| Queue session | session ID, user ID, event ID, join sequence, admission expiry, state |

**Identity matters:** a venue's A12 describes a physical seat. `(show_101, A12)` describes the ticket for that seat at one performance. A uniqueness constraint on this pair protects inventory identity. `sold_booking_id` is written only by the final sale transaction and is never overwritten by another buyer in this scoped design.

**Additional ownership fields qualify the simplified picture.** Redis and PostgreSQL cannot be checked and committed atomically together. Persisting the current reservation token and deadline on the Ticket rows lets a short database transaction reject an old checkout after ownership changes. Redis still supplies the diagram's fast, expiring hold keys. The database marker makes ownership validation and the sale one indivisible decision; it does not keep a database transaction open during the 10-minute checkout.

```text
Redis event cache:
  event:show_101:v7 -> {title, startTime, venue, performer, staticSeatMap}
  Illustrative cache TTL: 5 minutes, with invalidation on catalog edits.

Redis seat hold:
  hold:{show_101}:A12 -> random token for booking b_701, attempt 1
  TTL: 600 seconds; all seats in the selection share one server deadline.

PostgreSQL Ticket:
  event_id = show_101, seat_id = A12
  price_minor = 150000, currency = INR
  reservation_token = token_for_b_701_attempt_1
  reservation_expires_at = 2026-11-16T18:10:00Z
  sold_booking_id = null

PostgreSQL Booking:
  booking_id = b_701, user_id = u_42, status = PENDING
  items = [A12, A13], total_minor = 300000, currency = INR
  expires_at = 2026-11-16T18:10:00Z
  payment_intent_id = null
```

The sample price is ₹1,500 per seat, so two seats cost ₹3,000 before any separately modeled fees. Prices are resolved by the server and saved with the booking. The browser cannot submit a cheaper amount.

**Lifecycle:** a ticket is effectively available when it is unsold and has no unexpired durable reservation. A Redis hold can temporarily make reservation attempts more restrictive, such as during crash cleanup. Sold status always takes precedence over hold expiry.

```text
Booking:
  PENDING -> PAYMENT_PENDING -> CONFIRMED
  PENDING / PAYMENT_PENDING -> EXPIRED or FAILED
  Successful payment without valid inventory -> REFUND_PENDING -> REFUNDED

Inventory:
  AVAILABLE -> HELD -> SOLD
  HELD -> AVAILABLE when its reservation expires or is released
```

`PAYMENT_PENDING` does not extend the deadline in this design. A late payment can move an expired booking into refund recovery, but never automatically revive its seat ownership. Refund retries remain durable until the provider confirms the outcome.

**Storage responsibilities:** PostgreSQL owns durable catalog, ownership, booking, and recovery records; Elasticsearch holds a rebuildable catalog search projection. Redis Event Cache stores reusable descriptions and seat geometry. Redis Seat Holds stores temporary coordination state. Waiting Room Redis stores queue and admission state during peak sales. These Redis roles should have separate capacity and eviction policies; losing event-cache entries is acceptable, while evicting active holds or admission sessions disrupts checkout.

> **Interviewer:** Why store both tickets and bookings?
>
> **Candidate:** A ticket is the inventory unit; a booking groups several units under one buyer, price, deadline, and payment. One transaction can sell both A12 and A13 and confirm their shared booking, or roll everything back. A booking record also lets a buyer recover the outcome after losing an HTTP response.

### Core APIs

Names on the source image are logical calls. These HTTP routes are illustrative equivalents, not a required implementation.

| API / function | Purpose |
| --- | --- |
| `GET /events/search?keyword=music&start=...&end=...&cursor=...` | Public discovery through `searchEvents()`; bounded result pages |
| `GET /events/{eventId}` | `getEventDetails()`; metadata and static seat geometry |
| `GET /events/{eventId}/seats?section=A` | `getSeatMap()`; sold seats and current reservations for a bounded area |
| `POST /events/{eventId}/bookings` | `reserveSeats()`; authenticated, idempotent, all-or-nothing hold |
| `POST /bookings/{bookingId}/payment` | Start checkout; the diagram's `confirmBooking()` request initiates payment rather than declaring a completed sale |
| `GET /bookings/{bookingId}` | Retrieve the authenticated owner's current booking outcome |
| `POST /events/{eventId}/queue/sessions` | `joinQueue()`; peak sales only |
| `GET /queue/sessions/{sessionId}/updates` | SSE queue-position and admission updates; peak sales only |
| `POST /webhooks/stripe` | Provider-only `paymentWebhook()`; authenticate with Stripe signature verification |
| `acquireSeatHold()`, `commitBooking()`, `admitSession()` | Internal operations, not public bypass endpoints |

**Reservation example:**

```http
POST /events/show_101/bookings
Authorization: Bearer <user-credential>
Idempotency-Key: reserve-request-701
Content-Type: application/json

{"seatIds":["A12","A13"],"queueSessionId":"qs_42"}
```

```json
{
  "bookingId": "b_701",
  "status": "PENDING",
  "seatIds": ["A12", "A13"],
  "totalMinor": 300000,
  "currency": "INR",
  "expiresAt": "2026-11-16T18:10:00Z"
}
```

Return `201 Created` only after the complete reservation is durable. `queueSessionId` is required only when the show's peak-sale admission policy is enabled. Do not expose internal hold-owner tokens as credentials that clients can choose or forge.

**Meaningful errors:** `409 SEAT_UNAVAILABLE` if any selected seat cannot be reserved; `410 BOOKING_EXPIRED` if checkout's deadline passed; `403 ADMISSION_REQUIRED` when a peak-sale buyer lacks admission; `429` for abusive request rates; `503` when inventory cannot be safely checked. Queue joining returns a queue session, not a successful reservation. A payment-start response reports `PAYMENT_PENDING`; only a subsequent booking lookup can report `CONFIRMED` after the database commit.

Store request idempotency keys with the user, operation, payload hash, and durable result. Reusing a key with a different seat selection is an error. A retry after a timeout retrieves the original booking rather than acquiring fresh seats. Concurrent requests with the same key must serialize on a unique database record.

## 4. High-Level Design and Component Details

### 4.1 Build the design from the base diagram

Start with **Client → CDN → Gateway**. The Gateway routes discovery to Search Service, event reads to Event Service, and reservations to Booking Service. Attach each service to its depicted stores. For peak sales, the optional Waiting Room sits before admission to booking. Stripe completes the payment interaction asynchronously through a webhook.

```mermaid
flowchart TD
    C["Client: web / mobile"] -->|"HTTPS"| CDN["CDN: public pages and static assets"]
    CDN -->|"forward() on origin requests"| G["Gateway: authenticate, rate limit, route"]
    G -->|"searchEvents()"| S["Search Service"]
    S -->|"searchIndex()"| ES["Elasticsearch: catalog and query cache"]
    S -->|"loadEventSummaries()"| PG["PostgreSQL: Event, Venue, Performer, Ticket, Booking"]
    G -->|"getEventDetails() / getSeatMap()"| E["Event Service"]
    E -->|"getCachedEvent()"| EC["Redis Event Cache"]
    E -->|"loadEvent()"| PG
    PG -.->|"CDC: catalog updates"| ES
    G -->|"reserveSeats() / confirmBooking()"| B["Booking Service"]
    G -->|"joinQueue(): peak sales only"| W["Waiting Room: Redis queue and admission"]
    W -->|"admitSession(): peak sales only"| B
    B -->|"acquireSeatHold()"| H["Redis Seat Holds: owner token, 10-minute TTL"]
    B -->|"commitBooking()"| PG
    B -->|"createPaymentIntent()"| ST["Stripe"]
    ST -.->|"paymentWebhook(): asynchronous"| B
```

Solid service/store arrows show calls; responses return on those connections. Dashed arrows distinguish asynchronous CDC and payment notification. The diagram's payment-intent connector is drawn as a call, while payment completion arrives later through the webhook. Queue-position messages back to the client and database ownership fields are supporting details described in prose, not extra primary services.

| Component | What it does |
| --- | --- |
| Client | Renders search, seat geometry, availability, queue updates, and the checkout deadline |
| CDN | Serves cacheable public content near buyers; forwards API requests and cache misses to the Gateway |
| Gateway / API Gateway | Authenticates buyers where required, rate limits traffic, routes calls, and applies the sale's admission policy |
| Search Service | Applies keyword/date filters, queries Elasticsearch, and loads current result summaries from PostgreSQL |
| Elasticsearch | Searches catalog documents and reuses eligible queries; never authorizes inventory ownership |
| Event Service | Combines reusable metadata with current show-seat state for the event page |
| Redis Event Cache | Avoids repeated reads of descriptions, venue data, and static seat geometry |
| PostgreSQL | Stores shared relational data and atomically commits booking ownership and sale outcomes |
| Booking Service | Coordinates reservations, admission checks, payment requests, confirmation, and compensation |
| Redis Seat Holds | Coordinates temporary seat acquisition using owner tokens and 10-minute expiry |
| Waiting Room | Optionally orders peak-sale sessions, publishes progress, and limits admitted buyers |
| Stripe | Processes payments and sends signed payment notifications |
| CDC path | Asynchronously propagates committed catalog changes from PostgreSQL into Elasticsearch |

The shared PostgreSQL box is intentional. Services can own different write responsibilities while still using one relational database. Booking and Ticket writes need a shared transaction; introducing separate databases for those two tables would complicate the main correctness requirement.

### 4.2 Complete request flow — match the diagram's steps

The main drawing labels calls rather than numbers. The following discovery ordering is explanatory; the five booking steps preserve the numbered workflow on the right of the image.

**Browse and search:**

1. The client sends HTTPS traffic. The CDN serves eligible public pages and static assets; origin requests continue through `forward()` to the Gateway. Personalized checkout, queue sessions, and mutable availability responses bypass shared caching.
2. The Gateway invokes `searchEvents()`. Search Service calls `searchIndex()` with keyword/date filters, obtains event IDs and ranking, and uses `loadEventSummaries()` to batch-load bounded summaries from PostgreSQL while preserving search order. Search results can lag catalog edits.
3. For `getEventDetails()` and `getSeatMap()`, Event Service uses `getCachedEvent()` for reusable metadata. On a miss, `loadEvent()` reads PostgreSQL and populates the cache. Current inventory comes from PostgreSQL independently of the static cache entry.
4. Catalog edits commit to PostgreSQL first. The separate CDC path updates Elasticsearch afterward. CDC is not part of each user's synchronous search request.

**Booking workflow from the image:**

1. **Select seats.** During a peak sale, the Gateway sends `joinQueue()` to Waiting Room. `admitSession()` authorizes the session to enter seat selection; Booking Service rechecks admission before every new reservation. Normal sales use the direct path. The client chooses seat IDs from a snapshot, and `reserveSeats()` revalidates them.
2. **Hold for 10 minutes.** Booking Service calls `acquireSeatHold()` for the entire selection, persists a pending booking and matching durable ownership markers, and returns the common expiry. If any seat fails, release this attempt's partial holds and return a conflict. Abandonment makes the seats claimable again at expiry.
3. **Start payment.** The client starts checkout for its booking. Booking Service validates the buyer and deadline, then calls `createPaymentIntent()` with the server-calculated amount and booking association. The client completes Stripe's payment interaction. A client redirect or success animation does not authorize a sale.
4. **Receive webhook.** Stripe invokes `paymentWebhook()`. Verify its signature, identify the booking and stored PaymentIntent, and validate the payment state, amount, and currency. An already completed notification has no additional business effect.
5. **Confirm in PostgreSQL.** `commitBooking()` locks the relevant durable records briefly, verifies that all selected seats still belong to this unexpired reservation and are unsold, then sells the seats and confirms the booking in one transaction. After commit, compare-and-delete this booking's Redis holds. If the reservation cannot be fulfilled, persist a void/refund obligation rather than confirming it.

The client retrieves the result through the booking-status API. A slow webhook produces a pending state, not a fabricated success. Service crashes and retries are handled through durable state as described below.

### 4.3 Reserve the whole selection and expire abandoned holds

The basic Redis operation is an atomic conditional set:

```text
SET hold:{show_101}:A12 <unique-attempt-token> NX PX 600000
```

`NX` means create only when absent; `600000` milliseconds is 10 minutes. Use a random token per booking attempt rather than a user ID: one user can have multiple attempts, and cleanup from one attempt must not remove another's hold. Release or modify a hold only with an atomic token comparison. The [Redis distributed-lock documentation](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) explains unique owner values, safe release, and the limitations of failover-based locks.

**Chosen multi-seat approach:** put a show's hold keys in one Redis Cluster hash slot, using the shared `{show_101}` tag. A bounded Lua operation first checks every selected key and then sets all of them with one common deadline. It may recognize existing keys with the same attempt token when resuming a retry, but must reject another attempt's token and must not extend the saved deadline. A six-seat maximum bounds its work. Redis Cluster requires keys used by such a multi-key operation to share a slot; see the [Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/).

The database and Redis still form two separate writes. Use this order:

```text
1. Establish a durable idempotent reservation attempt and its server deadline.
2. Acquire every Redis hold with this attempt's token and that deadline.
3. In a short PostgreSQL transaction:
   lock selected Ticket rows in stable seat-ID order;
   require this attempt's deadline to still be in the future;
   require every ticket to be unsold and free of another unexpired owner;
   write the reservation token and expiry, BookingItems, and PENDING status;
   otherwise roll back the entire selection.
4. Return the successful booking only after step 3 commits.
5. On a known failure, compare-and-delete only this attempt's Redis holds.
```

Use the deadline's remaining lifetime on retries rather than restarting a fresh 600-second timer. A duplicate request with a completed durable result returns that result. An incomplete attempt is resumed or failed through its unique idempotency record; it cannot silently create a second booking.

If the process crashes after Redis acquisition but before the database commit, temporary keys may block seats until cleanup or expiry, but no booking is falsely confirmed. If the database commit succeeds and the response is lost, retrying retrieves the saved booking. If commit outcome is unknown, first resolve it from PostgreSQL; do not assume rollback and release a potentially successful reservation.

**Why the database marker matters:** after Redis failover, a missing key may make a second buyer's Redis acquisition succeed. PostgreSQL still rejects that buyer while the first reservation's durable deadline is valid. When the deadline passes, a new short transaction can replace the old marker. Redis loss can impair availability and the displayed experience, but cannot bypass the final ownership guard.

Explicit early release follows the same ownership rule: clear this attempt's durable markers in a short transaction, then compare-and-delete its Redis keys. A stale cancellation cannot clear a replacement owner's markers. If either cleanup is delayed, the result may be temporary unavailability; a sold ticket remains sold.

**Worked example:** buyer A reserves A12 and A13 at 12:00, with a 12:10 deadline. At 12:03, buyer B requests A13 and A14; the complete attempt fails, and A14 must not remain held for B. If A abandons checkout, A's keys expire at 12:10. Buyer C can then reserve A12 and A13 by replacing their expired durable markers in a short transaction. No cleanup job must run exactly at 12:10 to make this possible.

| Approach | Benefit | Limitation |
| --- | --- | --- |
| Keep database row locks open through checkout | Simple exclusive ownership concept | Holds connections and locks while the user thinks; rejected here |
| Store status and expiry only in PostgreSQL | One authoritative system; expired rows can be reclaimed during a short transaction | More reservation contention reaches the database; a valid simpler alternative |
| Redis TTL holds plus durable owner validation | Matches the source architecture and rejects stale checkout attempts at commit | Two stores require careful failure recovery; chosen here |

> **QNA:** Does a TTL guarantee that a seat becomes bookable at an exact millisecond?
>
> It defines a logical deadline. Request scheduling, clock differences, and cleanup can still affect when a buyer observes availability. Use server deadlines and an authoritative database clock for ownership changes; never rely on the browser clock or a key-expiry notification for correctness. A periodic sweep cleans stale records, while request-time expiry checks permit reclamation even if that sweep is delayed.

### 4.4 Build the seat map without caching away correctness

The picture says to exclude sold seats and unexpired holds. That means those seats are unavailable for selection; their geometry can remain visible and colored appropriately.

**Separate static and changing data.** Cache the venue seat coordinates, event description, and performer details in Redis Event Cache. Read sold status and durable reservation token/expiry from PostgreSQL for the requested show or section. The durable marker mirrors accepted holds, so Event Service can determine unavailable seats along the depicted `loadEvent()` path without scanning Redis keys.

```text
if sold_booking_id exists:
    display SOLD
else if reservation_expires_at > authoritative current time:
    display HELD
else:
    display AVAILABLE
```

A brief Redis-only acquisition before the database write can be invisible on the map; selecting it may receive a conflict. This is acceptable because a seat-map response is a snapshot. Never use it as proof that a subsequent hold must succeed. Use the writer, or a read path with explicit lag bounds, when fresh inventory matters. Read replicas can serve less sensitive catalog reads.

The image does not add a live seat-update transport. Bounded refreshes are sufficient for the base flow; pushing seat changes is a possible extension. Even with push updates, a race between display and reservation remains. Queue-position SSE/WebSocket updates are a separate, explicitly depicted requirement.

**Invalidate metadata** when catalog versions change and use TTL as a fallback. Coalesce cache misses so a single popular event expiring does not cause thousands of identical database loads. The CDN can retain public assets much longer than dynamic inventory responses.

### 4.5 Make payment confirmation atomic and retryable

**Two independent facts must be checked:** Stripe received the expected money, and the booking still owns the full selection. A successful charge alone cannot choose the winner of an inventory race.

Create the PaymentIntent using a stable provider idempotency key such as `payment:b_701:attempt_1`; store its ID and reuse the same request when a network outcome is uncertain. Stripe documents safe request retries using [idempotency keys](https://docs.stripe.com/api/idempotent_requests). Tokenized or hosted payment collection keeps raw card fields out of these application API payloads.

Validate webhook signatures against the original request body, and expect duplicate or out-of-order events. The [Stripe webhook guide](https://docs.stripe.com/webhooks) describes signature verification, retries, and delivery behavior. Booking state, PaymentIntent identity, and event processing records must jointly prevent repeated business effects; event-ID deduplication alone is insufficient when different events concern the same payment.

**Illustrative finalization logic:**

```text
Verify provider signature and successful payment details before finalization.

BEGIN
  Lock the Booking row.
  If already CONFIRMED for this PaymentIntent: return the saved outcome.
  Validate PaymentIntent ID, total, currency, and allowed booking state.
  Lock all selected Ticket rows in stable seat-ID order.
  Obtain authoritative current time after waiting for locks.

  Require every Ticket to be:
    unsold,
    owned by this booking's reservation token,
    and unexpired at this decision time.

  If every condition holds:
    conditionally set sold_booking_id on every selected Ticket;
    require affected-row count = the complete selection size;
    mark Booking CONFIRMED and record payment-event processing.
  Otherwise:
    sell no tickets;
    persist REFUND_PENDING and the payment-event outcome.
COMMIT

After commit: release only matching Redis keys, or run refund recovery.
```

If any conditional update fails, roll back all sale writes before recording the compensation outcome in a safe follow-up transaction. Keep external Stripe requests outside database transactions. [PostgreSQL row-level locks](https://www.postgresql.org/docs/18/explicit-locking.html) last until transaction end; acquiring rows in a consistent order reduces deadlocks. Locks here cover milliseconds of validation and writes rather than the user's checkout interval.

**Expiry during finalization:** define ownership at the guarded database decision after row-lock acquisition. Use a database wall-clock reading taken after the locks, rather than a timestamp captured before a potentially long wait. A newer reservation cannot replace the markers while those rows are locked. If the old deadline has already passed, reject the old purchase even when Redis still has a stale key. If a new owner has replaced the markers, the old token fails. This closes the gap left by a separate “check Redis, then later write SQL” sequence.

**Late-payment example:** A's reservation expires at 12:10. B takes ownership at 12:10:02. A's successful-payment webhook arrives at 12:10:05. A cannot overwrite B's token or sell the seats; A enters refund recovery. If B's payment later succeeds while B's reservation is valid, only B can confirm.

**Compensation is durable work.** A Booking Service recovery task scans PostgreSQL for `REFUND_PENDING` payments and retries the same provider refund operation with a stable idempotency key until its outcome is known. A captured payment needs a refund; an uncaptured authorization may be canceled. This is supporting behavior inside the depicted Booking Service, not an added message-broker component. Alert on old recovery records and reconcile uncertain outcomes against Stripe.

Return a successful webhook response only after processing is committed or a durable recovery obligation is saved. Transient failures before that point request provider retry. A periodic reconciliation task also checks long-pending PaymentIntents, so permanent reliance on one webhook delivery does not strand paid customers. A confirmed booking remains confirmed when a delayed failure event from an earlier payment step arrives.

> **Interviewer:** Can you promise exactly-once processing across Stripe, Redis, and PostgreSQL?
>
> **Candidate:** No single transaction covers them. I can enforce one database sale per seat, reuse payment requests safely, make webhook effects idempotent, and durably retry compensation. There can still be a period where money has moved and booking recovery is pending. That interval must be visible and monitored.

### 4.6 Enable the Waiting Room only during peak sales

The Waiting Room controls **who may enter seat selection**, while seat holds control **which seats an admitted buyer owns**. Their lifetimes and identities are separate.

1. `joinQueue()` creates or retrieves a session bound to a user and show. Assign a server-generated monotonic sequence for ordering; retries retain their existing position.
2. Keep the ordered queue in Redis and send periodic position updates using **SSE** as the primary choice. Queue updates are server-to-client messages, so WebSocket is an alternative when bidirectional messaging is needed.
3. An admission controller inside Waiting Room atomically takes the next eligible sessions and records expiring admission state. Meter releases according to active checkout sessions, database saturation, and inventory remaining.
4. `admitSession()` authorizes entry to booking. The buyer continues through authenticated APIs; Booking Service checks that the session belongs to this user/show and has not expired before issuing a new hold.
5. On disconnect, retain the session for a bounded reconnect period rather than immediately granting a fresh queue position. On exhaustion, stop admission and communicate that the show is sold out.

As a supporting choice, use an individual expiring admission key per session or an expiry-scored sorted set. Setting one TTL on a Redis set does not give each member a separate expiry. An admission timeout must also not revoke seats already reserved within their independent 10-minute ownership deadline; it governs whether a new reservation may start.

Queue position is approximate progress information. Abandonment, variable checkout times, and failed payments make exact wait-time promises unreliable. Bound queue size and session creation rates to keep the Waiting Room from becoming an unlimited memory sink.

> **QNA:** Is the waiting queue a background queue that purchases tickets later?
>
> No. It admits people to an interactive flow. Joining the queue neither selects seats nor authorizes a future charge. A buyer who never enters checkout cannot receive an automatic purchase later.

### 4.7 Keep search synchronized through CDC

The source arrow runs **PostgreSQL → Elasticsearch**, labeled **CDC**, or change data capture. It carries catalog changes, not synchronous booking decisions.

As an implementation assumption, snapshot the catalog and then consume committed changes from a checkpoint so edits during indexing are not lost. Apply changes by stable event ID and version; a replayed or older update must not overwrite a newer document. Venue or performer edits may require refreshing the event documents that include those fields. Handle deletions and canceled shows explicitly.

An interrupted pipeline resumes from its saved position. If its history is unavailable, rebuild the index and switch reads only after the replacement is ready. Monitor lag and failed updates. None of this makes Elasticsearch an inventory authority: a show can still appear in search after selling out, and Booking Service must reject unavailable seats.

The depicted Search Service reads Elasticsearch for matching/ranking and PostgreSQL for bounded summaries. Avoid one SQL request per hit; batch by event IDs and limit page size. Use the depicted query cache for repeatable search/filter work, without treating its cached results as a stock count.

## 5. Address Scale, Failures, and Trade-offs

| Concern | Simple approach | Trade-off |
| --- | --- | --- |
| Broad discovery traffic | CDN, Redis metadata cache, bounded search, and horizontally scaled services | Cache freshness and invalidation need explicit policies |
| One very popular show | Enable Waiting Room and cap admitted sessions | Buyers wait; application scaling cannot remove seat contention |
| One hot Redis slot | Keep bounded show-level scripts; meter admission | Hash-tagging a show simplifies multi-seat atomicity but concentrates its traffic |
| Redis hold failure | Reject new reservations when holds cannot be safely established; preserve durable ownership | Reduced booking availability; confirmed sales remain safe |
| PostgreSQL writer unavailable | Stop reservations/confirmation; continue eligible cached browsing | Checkout waits for recovery; uncertain payments need reconciliation |
| Stripe timeout | Keep payment pending and retry/retrieve using stable identifiers | A network timeout is not proof that payment failed |
| Duplicate or late webhook | Lock booking state, deduplicate effects, validate owner/deadline, compensate if necessary | Recovery may outlast the checkout request |
| Waiting Room unavailable | Pause peak-sale admission and preserve recoverable sessions | Queue continuity can degrade; do not bypass admission to flood booking |
| Elasticsearch or CDC failure | Serve eligible cached discovery and restore/rebuild the index | Search may be unavailable or stale; inventory correctness is unaffected |
| Multiple regions | Assign each show one authoritative write region | Remote buyers pay network latency; failover requires fencing the old writer |

### Hotspots and partitioning

Scale stateless Search, Event, and Booking Service instances independently. Add database read replicas for catalog reads and shards for groups of shows when the single writer is insufficient. Keeping all tickets for a booking in the same database shard preserves the local transaction; the assumed API books one show at a time.

Sharding by show does not divide contention within one blockbuster performance. The single-show Redis hash tag has the same limitation. Begin with admission control and short transactions. Section-based partitioning is an extension that adds complexity when one selection spans sections; it should not silently replace the image's whole-selection guarantee. Replication provides recovery and read capacity; it is not write sharding.

### Failure boundaries and recovery

**Redis restart or failover:** acknowledged hold keys can be lost under some replication/failover arrangements. Treat Redis as temporary coordination, retain PostgreSQL ownership, and avoid issuing new holds while the state is uncertain. A missing key does not mean the ticket is unsold or that an unexpired durable owner can be ignored. Separate hold storage from an evictable metadata cache and monitor memory pressure before write failures occur.

**Database failover:** use a single authoritative writer with a replication durability policy appropriate for paid sales. Async failover can lose acknowledged writes; it cannot support an unconditional claim that every confirmed sale survives failover. If that requirement is strict, use synchronous durable replication and fence the old writer before admitting writes on its replacement, accepting availability and latency costs.

**Crash after payment but before confirmation:** the booking remains pending, and webhook retry or reconciliation reruns the guarded decision. If the deadline is now past, refund the charge. Choosing to honor the payment's earlier timestamp instead would require a different inventory policy, because another buyer may already own those seats.

**Crash after database confirmation but before Redis cleanup:** the database shows sold seats and a confirmed booking. Retry returns the same result; stale hold keys expire naturally. Cleanup must compare tokens so an old task cannot delete a different attempt's keys.

**Crash during refund:** preserve the pending obligation and provider request identity. Retry or query the provider to resolve an ambiguous result before marking it refunded. Do not clear the obligation merely because a refund HTTP request was sent.

**Abuse and fairness:** authenticate reservations, bind queue sessions to user/show, rate limit hold churn, cap seats and active attempts per buyer, and reject reused or forged admission credentials. IP limits are an additional signal; shared networks mean they cannot be the sole buyer identity. Bots can still create many identities, so strict one-person fairness is a separate product and identity problem.

> **Interviewer:** What if buyers in two regions must reserve the same seat independently during a network partition?
>
> **Candidate:** That conflicts with guaranteed unique ownership if both regions accept sales without coordination. Route the show to one write authority and reject or delay inventory operations when it cannot be reached. A second region may serve public catalog data, but it cannot independently decide that the same seat is available.

### Operational signals

Monitor discovery p95/p99 latency, cache-hit ratio, cache-miss bursts, search errors, and CDC lag. For booking, track reservation latency, contention failures, active holds, expired checkouts, database lock waits, deadlocks, and conditional-write conflicts. For Waiting Room, track queued and admitted sessions, admission rate, update fan-out, disconnect/reconnect rate, and queue-state loss.

Payment signals include webhook age, pending-payment age, signature failures, duplicate delivery rate, refund backlog, and reconciliation mismatches. **Two confirmed owners for one show/seat is an invariant violation**; database constraints and guarded writes should prevent it, while audits provide detection. A separate mismatch to alert on is a successful payment with neither a confirmed booking nor a recorded recovery obligation.

## Temporary Seat Hold vs Confirmed Ticket Sale

| Area | Temporary seat hold | Confirmed ticket sale |
| --- | --- | --- |
| Purpose | Give one buyer time to check out | Establish durable purchased ownership |
| Identity | Booking-attempt owner token | Confirmed booking ID |
| State | Redis key plus durable reservation marker | PostgreSQL Ticket and Booking rows committed together |
| Lifetime | 10 minutes in the source design | Persists beyond the checkout session |
| Expiry | Unsold inventory can be reclaimed after deadline | Hold expiry never reverses a sale |
| Failure response | Resolve/reject uncertain reservations and retry safely | Recover the committed outcome; never sell again |
| Authority | Successful reservation establishes a temporary right | Guarded database transaction decides the sale |

For example, deleting `hold:{show_101}:A12` at 12:10 cannot make a seat sold at 12:05 available again. Conversely, a charge received at 12:11 cannot revive the reservation that expired at 12:10. Temporary access, seat ownership, and payment are related states with different rules.

## Summary

Use the **CDN and Redis Event Cache** for reusable content, **Elasticsearch with PostgreSQL CDC** for discovery, and **Event Service** to combine seat geometry with current inventory. **Booking Service** acquires complete 10-minute Redis holds and records their durable owners. A verified **Stripe webhook** triggers one guarded PostgreSQL transaction to sell all selected seats and confirm the booking. Enable **Waiting Room only for peak sales**, and retain recovery records for payments that cannot be fulfilled. Database ownership checks preserve correctness when caches, leases, and payment notifications disagree.

**Recall order:** Clarify → Requirements → Estimate → Models/APIs → Discovery and booking flow → Holds and ownership → Payment confirmation → Peak admission → Scale/failures → Summarize.
