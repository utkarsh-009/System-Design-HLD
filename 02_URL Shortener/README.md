![URL Shortener — Snowflake ID Generation](%20URL%20Shortener.png)

# URL Shortener

A URL shortener converts a long URL into a compact link and redirects visitors to the original destination. This design uses **Snowflake IDs + Base62 encoding** to generate unique short codes across multiple servers, a **Database** for durable mappings, and **Redis** for fast lookups of popular links.

The image defines the architecture. Traffic estimates, service targets, APIs, database technology, and operational policies below are explicit design assumptions where the image leaves details open.

## 1. Problem Clarification and Requirements

### Clarification questions asked by the candidate

1. **What are the main operations?**

   Create a short URL from a long URL, then resolve the short code when someone visits it. The image also supports an optional custom alias and stores expiry information. Analytics, billing, and a management dashboard are outside this design's scope.

2. **Should the same long URL always produce the same short code?**

   Assume no global deduplication. Two creation requests may produce different short links for the same destination, allowing different owners and expiry settings. A retried creation request can use an idempotency key to return its original result; this is a supporting API choice rather than a component in the image.

3. **How are codes generated without collisions?**

   Follow the diagram: generate a unique Snowflake ID and encode the entire integer in Base62. This is an encoding operation, not a truncated hash. Uniqueness depends on correct node-ID allocation, clock handling, and sequence management. Custom aliases need a separate atomic uniqueness check because they are chosen by users.

4. **Are aliases and destinations editable? Can links expire?**

   The image supports aliases and an expiry field. Assume destinations are immutable after creation, with optional expiry. Treat codes as case-sensitive and never reuse an expired code for a different destination. This prevents old links from unexpectedly redirecting to a new owner's content.

5. **What scale and latency should we target?**

   For sizing, assume 100 million new links/day and 10 billion redirects/day, with a 3× peak factor. Illustrative targets are below 100 ms p99 server-side redirect latency, below 200 ms p99 creation latency, and 99.99% redirect availability. These are goals to validate, not measured capabilities.

6. **Should redirects use HTTP 301 or 302?**

   The diagram permits both. Choose **302** for this design so browsers do not retain a permanent redirect after server-side expiry or removal. Set an explicit cache policy. Use 301 only where permanent client-side caching fits the product contract. Redirect status semantics are defined in [HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html#name-redirection-3xx).

7. **What happens when Redis, the database, or ID generation fails?**

   Redis is an optimization: a miss or outage falls back to the database, subject to capacity protection. Creation requires a successful durable database write. If a generator cannot safely issue a unique ID, reject creation temporarily; existing links can still redirect.

**Clarified problem statement:** Design a distributed URL shortener behind a Load Balancer. The URL Shortener Service validates long URLs, accepts optional aliases, generates automatic codes through Snowflake and Base62, persists mappings, and caches hot mappings in Redis. Visitors receive a 302 redirect for active links. Support expiry, horizontally scalable service instances, and independent handling of creation and redirect failures.

### Functional requirements — what it does

- **Create links:** accept an HTTP/HTTPS destination and return a short URL after durable storage succeeds.
- **Generate unique codes:** use distributed Snowflake IDs and full Base62 encoding for automatic links.
- **Support aliases:** reserve a user-selected alias only if it is valid and unclaimed.
- **Resolve links:** fetch the destination from Redis or the database and return a redirect.
- **Track ownership and expiry:** store `longURL`, `createdAt`, `userId`, and `expiry` under `shortCode`, as shown in the image.
- **Handle invalid links:** return an appropriate error for unknown, expired, or invalid codes.

### Non-functional requirements — how well it works

- **Fast reads:** meet the assumed redirect latency target by caching popular mappings.
- **Available redirects:** aim for the assumed availability target using healthy service instances, replicated storage, and controlled database fallback.
- **Scalable:** add service instances, database partitions, and cache capacity as workload grows.
- **Correct writes:** enforce unique codes and acknowledge creation only after a successful database commit.
- **Predictable expiry:** check expiry even on cache hits; a cached record must not extend a link's lifetime.

## 2. Back-of-the-Envelope Estimation / Traffic Estimation

**Sizing assumptions:** 100M creations/day, 10B redirects/day, a 3× peak factor, and an average 500-byte logical mapping record. The record estimate includes the average URL and metadata; it excludes indexes, replication, database overhead, and backups.

| Estimate | Calculation | Result |
| --- | --- | --- |
| Average creation rate | 100M ÷ 86,400 | ~1,157 requests/sec |
| Peak creation rate | 1,157 × 3 | ~3,472 requests/sec |
| Average redirect rate | 10B ÷ 86,400 | ~115,741 requests/sec |
| Peak redirect rate | 115,741 × 3 | ~347K requests/sec |
| Read/write ratio | 10B ÷ 100M | 100:1 |
| New logical storage/day | 100M × 500 bytes | ~50 GB |
| Logical storage/year | 50 GB × 365 | ~18.25 TB before expiry/deletion |
| Illustrative hot cache | 10M records × 500 bytes | ~5 GB payload, plus Redis overhead |
| DB redirect reads at 95% cache hit rate | 347K × 5% | ~17.4K reads/sec at peak |

At the same illustrative cache hit rate, Redis serves about 330K successful lookups/sec at peak, but **all 347K redirect requests still perform a cache lookup**. An outage can push database redirect demand toward the full 347K/sec, so capacity planning must include degraded operation.

With three complete database copies, one year's retained mappings would occupy about 54.75 TB of logical replicated data before indexes and overhead. Expiry reduces retained data only when records are actually removed; keeping a non-reuse record for expired codes also consumes storage.

> **QNA:** Why estimate reads and writes separately?
>
> Redirects dominate this workload. The design therefore benefits from fast key lookups and a hot-link cache, while creation needs durable writes and safe ID generation. A cache does not remove the need to size the database for misses, cold starts, and outages.

## 3. Define Core Data Models and APIs

### Core models

Core models describe the minimum information needed to create, own, store, and resolve a link.

| Model | Essential fields |
| --- | --- |
| URL mapping | `shortCode`, `longURL`, `createdAt`, `userId`, `expiry` |
| Generator state | Node ID, last timestamp, sequence, shared custom epoch |
| Cached mapping | `shortCode` → `longURL` and `expiry` |
| Optional idempotency record | Owner/request key, original result, retention deadline |

**Illustrative database record:**

```json
{
  "shortCode": "gH7K2p",
  "longURL": "https://example.com/articles/distributed-systems",
  "createdAt": "2026-10-24T00:00:00Z",
  "userId": "user_123",
  "expiry": "2026-11-24T00:00:00Z"
}
```

The code above is the image's illustrative code; it is not a verified encoding of the example Snowflake number. The encoding calculation is clarified in Section 4.4.

**Storage choice:**

- **Database:** the source of truth for `shortCode → longURL`. Assume a partitioned key-value or relational store with strongly enforced uniqueness on `shortCode`. The diagram intentionally leaves the product unspecified. A relational implementation can start with a unique primary key; a key-value implementation needs atomic conditional insert.
- **Redis:** stores hot mappings to reduce database reads. Use a key such as `url:gH7K2p`. Cache the expiry alongside the URL, and set cache TTL to the smaller of the normal cache lifetime and the remaining link lifetime.
- **Generator state:** lives with each active generator. Node-ID assignment and safe restart behavior are deployment concerns; they must preserve uniqueness without requiring a central database counter on every creation.

A raw Base62 code is case-sensitive. Database keys, routing, and cache keys must all distinguish `abc` from `Abc`. Choose partitioning that distributes code lookups; range partitioning by time-ordered raw IDs can concentrate new writes on one partition.

### Core APIs

These endpoints are illustrative contracts; the image specifies behavior rather than exact paths.

| API / function | Purpose |
| --- | --- |
| `POST /api/urls` | Create a short link from `longURL`, optional `alias`, and optional `expiry` |
| `GET /{shortCode}` | Resolve an active mapping and redirect |
| `nextId()` | Internal Snowflake generator call |
| `base62Encode(id)` | Internal conversion of the full ID into a code |

**Creation request:**

```json
{
  "longURL": "https://example.com/articles/distributed-systems",
  "alias": "design-notes",
  "expiry": "2026-11-24T00:00:00Z"
}
```

Return `201 Created` with the short URL only after storing the mapping. If the alias is omitted, generate a code. An invalid destination returns `400`; an alias conflict returns `409`; unavailable safe ID generation or durable storage returns `503`.

**Successful redirect:**

```http
HTTP/1.1 302 Found
Location: https://example.com/articles/distributed-systems
Cache-Control: no-store
```

For this design, return `404` for unknown codes and `410` for known expired links. Returning 410 requires retaining enough information to distinguish expiry from a code that never existed; physical deletion may instead lead to 404.

> **Interviewer:** Can we return the short URL before saving it to the database?
>
> **Candidate:** No. A user could immediately visit a link that does not yet resolve, and a failed write could lose it permanently. Commit the mapping first. Cache population is optional and can fail without invalidating an already committed link.

## 4. High-Level Design and Component Details

### 4.1 Build the design from the base diagram

The creation path is **Client/User → Load Balancer → URL Shortener Service → Snowflake ID Generator → Base62 Encoder → Database**. The response returns through the service and Load Balancer. Redis stores hot mappings for the separate redirect path.

```mermaid
flowchart TD
    C["Client / User"] -->|"1. Long URL + optional alias"| LB["Load Balancer"]
    LB --> S["URL Shortener Service"]
    S -->|"4. Request unique ID"| ID["Snowflake ID Generator"]
    ID -->|"5. Encode ID"| B["Base62 Encoder"]
    B -->|"6. Store mapping through service"| DB["Database"]
    DB <-.->|"7. Cache hot mappings through service"| R["Cache - Redis"]
    S -->|"8. Return short URL"| LB
    LB --> C
    V["Visitor opens short URL"] -.->|"Redirect 1"| LB
    S -.->|"Redirect 2-3. Check cache"| R
    S -.->|"Redirect 4. Read on cache miss"| DB
    S -.->|"Redirect 5. HTTP 302 + Location"| V
```

The image draws the encoder-to-database and database-to-cache arrows as logical data movement. **Implementation assumption:** the URL Shortener Service orchestrates the database insert and cache operations; the Base62 Encoder is a pure conversion function and the database does not autonomously push records into Redis. Generator and encoder boxes can be modules within each service instance rather than separate network services. This preserves their responsibilities without adding unnecessary request hops.

| Component | What it does |
| --- | --- |
| Client / User | Submits a destination and optional alias; receives the short URL |
| Load Balancer | Routes requests across healthy URL Shortener Service instances |
| URL Shortener Service | Validates input, checks aliases, orchestrates creation, and resolves redirects |
| Snowflake ID Generator | Issues unique numeric IDs using time, node identity, and a sequence |
| Base62 Encoder | Converts the complete numeric ID into a compact code |
| Database | Durably stores mappings and enforces code uniqueness |
| Cache (Redis) | Serves hot mappings and reduces database traffic |

### 4.2 Complete creation flow — match the diagram's steps

The main image labels creation steps **1 and 4–8**. Validation and routing are shown inside components without separate step-2/step-3 badges; they are explained below without inventing additional numbered image steps.

**1. Send request:** the client submits the long URL and optional alias. The Load Balancer routes the request to a healthy service instance. The service validates the URL, expiry, and alias syntax. It accepts only supported HTTP/HTTPS destinations and reserves internal paths such as `api` so aliases cannot shadow service routes.

If an alias is supplied, the service can check availability early for a helpful error, but correctness comes from the final atomic insert. That alias path bypasses automatic generation in steps 4–5.

**4. Generate unique 64-bit ID:** for an automatic code, call the Snowflake generator. It combines the current timestamp relative to the configured epoch, the assigned node ID, and the local sequence.

**5. Encode ID to short code:** encode the full integer in the configured Base62 alphabet. Do not truncate the result to force a fixed length.

**6. Store mapping:** atomically insert `shortCode → longURL` and its metadata into the database. Automatic codes and aliases share one uniqueness boundary. A collision with a previously claimed alias requires generating another automatic ID; an alias already taken returns 409.

**7. Cache hot mapping:** optionally populate Redis after the database commit. A redirect cache miss can also warm it later. Cache failure must not turn a successful durable creation into a lost mapping.

**8. Return short URL:** return the host and code to the client through the Load Balancer. A response lost after commit can cause a retry to create another link unless the optional idempotency contract is used.

### 4.3 Redirect flow — match the right-hand panel

1. **User hits short URL:** for example, `https://sho.rt/gH7K2p`.
2. **URL Shortener Service:** extract the case-sensitive code and look up the mapping in Redis. The visitor request also passes through the Load Balancer, omitted from the image's compact redirect panel.
3. **Cache (Redis):** on a hit, validate the cached expiry and use the destination. On a miss, continue to the database. A hit skips the database step.
4. **Database:** fetch the mapping by short code, reject missing or expired records, and optionally warm Redis with an expiry-bounded TTL.
5. **Redirect to original URL:** return 302 with the `Location` header. The browser then requests the original site; the shortener does not proxy the destination page.

> **QNA:** Why keep both Redis and a database?
>
> Redis speeds up popular lookups. The database preserves mappings when cache entries expire or Redis restarts. Using Redis alone would make the durability of every public link depend on the cache's storage guarantees.

### 4.4 Snowflake IDs and Base62 encoding

The image shows 41 timestamp bits, 10 node bits, and 12 sequence bits. These total **63 payload bits**; the conventional signed 64-bit representation has a leading unused sign bit.

```text
0 | timestamp: 41 bits | node ID: 10 bits | sequence: 12 bits

id = (milliseconds_since_epoch << 22)
     | (node_id << 12)
     | sequence
```

The original Snowflake implementation synchronizes generation, handles sequence rollover by waiting for a later millisecond, and rejects a backward clock. Its node identity is split into worker/datacenter fields, together occupying the image's 10-bit allocation. See the [original Snowflake implementation](https://github.com/twitter-archive/snowflake/blob/snowflake-2010/src/main/scala/com/twitter/service/snowflake/IdWorker.scala).

| Field | Meaning | Capacity implied by the image |
| --- | --- | --- |
| Timestamp | Milliseconds since one shared custom epoch, such as 2020 | About 69.7 years before exhaustion |
| Node ID | Distinguishes active generator identities | 1,024 values: 0–1,023 |
| Sequence | Distinguishes IDs within one node's millisecond | 4,096 values: 0–4,095 |

The sequence capacity is a bit-layout ceiling, not a benchmark. Validate real generation throughput and durable-write throughput separately. All nodes must use the same epoch and layout. Node IDs must be unique across the entire namespace, including regions.

**Why the combination avoids duplicate generated IDs:** different nodes differ in their node field; different milliseconds differ in their timestamp field; requests on one node in the same millisecond differ in sequence. This argument assumes the generator never repeats a `(timestamp, node, sequence)` combination. Duplicate node IDs, clock rollback, or an unsafe restart can violate that assumption.

**Ordering:** raw IDs are broadly time-ordered. They do not establish an exact global order across unsynchronized clocks, and variable-length Base62 strings do not necessarily sort chronologically as plain text.

**Base62** uses 62 characters. Fix one alphabet across all instances, for example:

```text
0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz
```

Repeatedly divide the integer by 62, map each remainder to a character, then reverse the characters. Since the complete integer is represented, two distinct IDs cannot produce the same encoded string under one alphabet.

**Image example qualification:** the image illustrates `198765432109 → gH7K2p`. With the alphabet above, the calculated result is:

```text
198765432109 → 3UxbUoH
```

The displayed six-character example cannot encode that number with ordinary Base62 digit values: `62^6 = 56,800,235,584`, less than `198,765,432,109`. Treat `gH7K2p` as an illustrative short URL, not a verified arithmetic result.

A full positive 63-bit Snowflake ID may need **up to 11 Base62 characters**. Six characters are not a universal length guarantee. Truncation would discard information and introduce collisions. In languages with limited integer precision, preserve the ID as a 64-bit integer, a big integer, or a decimal string rather than an imprecise floating-point number.

> **Interviewer:** Why not hash the long URL and take six characters?
>
> **Candidate:** A truncated hash can collide and needs collision detection and retries. Full Base62 encoding preserves a unique generated ID. It also means code length grows with the numeric value. Neither approach makes a link private; anyone who knows the code can try to access it.

### 4.5 Aliases, concurrent writes, and code ownership

Suppose two users request `design-notes` at the same time. Both may read “available.” Use an atomic insert-if-absent or a unique database key so only one wins. Do not rely on a check followed by an unconditional write.

Automatic codes must also pass this insert rule: an arbitrary alias could already equal a future generated Base62 code. Never overwrite the existing mapping. Persist enough code ownership information to honor the assumption that expired codes are not reused.

### 4.6 Cache hot mappings and expire them safely

Use cache-aside behavior: check Redis, read the database on a miss, then populate Redis. This explains the image's cache/database exchange without requiring database-managed cache writes.

For example, with a 10-minute normal cache TTL and a link expiring in two minutes, cache it for at most two minutes. Check its stored expiry on every redirect as well. The immutable-destination assumption avoids URL-update invalidation; adding edits or immediate revocation would require an explicit invalidation and consistency policy.

For a very popular link, simultaneous cache misses can flood the database. Coalesce lookups for the same code within an instance and limit database fallback concurrency. Briefly cache confirmed missing codes to reduce repeated invalid lookups; choose a short negative-cache lifetime and clear it when a code is created.

## 5. Address Scale, Failures, and Trade-offs

The replication, partitioning, admission control, and deployment policies below are supporting implementation choices for operating the image's components.

| Concern | Simple approach | Trade-off |
| --- | --- | --- |
| Growing redirect traffic | Add service instances and distribute database/cache keys | Storage and cache capacity must grow with traffic |
| One viral link | Cache its mapping and coalesce concurrent misses | One cache key can still become hot |
| Redis unavailable | Short timeout and bounded database fallback | Database demand may increase sharply |
| Database unavailable | Serve valid cache hits; fail creation and unresolved misses | The cache contains only part of the dataset |
| Database node failure | Replication and failover with a defined acknowledgement policy | Stronger durability can increase write latency |
| Duplicate node IDs | Exclusive assignment and safe ownership transfer | Deployment coordination is required |
| Clock moves backward | Stop that generator until safe time resumes | Temporary reduction in creation availability |
| Sequence exhausted in one millisecond | Wait for a later millisecond | Burst generation can be delayed |
| Multiple regions | Globally unique node IDs and explicit mapping replication | Cross-region read-after-create needs coordination |
| Expired links | Validate expiry and bound cache TTL | Removal and non-reuse metadata require lifecycle management |

**Generator restart:** resetting the sequence while reusing the same node and millisecond can repeat IDs. A restarted process must not resume generation until its timestamp is beyond any previously issued timestamp for that node. Persist a high-water mark or use an ownership/restart mechanism that establishes this safely. A unique database constraint provides a final guard, but repeated conflicts should trigger an alert rather than hide a broken generator.

**Database outage:** a Redis hit can still redirect if the cached record is valid under the immutable-link policy. A miss must not invent a destination. Return a temporary service error when storage is unavailable; do not confuse that with a confirmed 404.

**Regional failover:** unique IDs alone do not make mappings visible in every region. A newly created link routed to a lagging replica can appear missing. Choose a read-after-write strategy, such as routing recent reads to an authoritative region, or use storage whose consistency contract meets the requirement. This is additional operational policy, not a new component in the image.

**URL validation and abuse:** validate syntax and schemes without fetching the destination. Public short links can still point to malicious sites, so define abuse reporting and removal policies. If preview fetching is added later, it needs separate controls because the service would then make outbound requests to user-supplied destinations.

> **Interviewer:** Does this design eliminate every central bottleneck?
>
> **Candidate:** It removes the need for a central ID counter on each creation. The mapping database still receives every durable write, and redirect capacity still depends on Redis and database throughput. Node-ID assignment also needs coordination, although not once per generated ID.

**Monitor:** creation and redirect p99 latency, cache hit rate, Redis errors, database read/write saturation, cache-miss concurrency, redirect 404/410 rates, alias conflicts, generated-code insert conflicts, generator clock errors, sequence waits, and replication lag. Alert separately on creation failures and redirect failures because those paths can degrade independently.

## Single-Server vs Distributed URL Shortener

| Area | Single server | Distributed design in the image |
| --- | --- | --- |
| Request handling | One application handles creation and redirects | Load Balancer distributes traffic across service instances |
| ID generation | A local counter may be enough | Each active generator needs a distinct node identity |
| Mapping storage | A local database can support an early deployment | Shared durable mappings need replication and eventual partitioning |
| Caching | Local memory benefits only one process | Shared Redis caches hot links for multiple instances |
| Failure handling | Process failure can stop both operations | Healthy instances continue; shared dependencies need their own failover |
| Operational complexity | Fewer moving parts | Clock safety, node ownership, and cache/storage capacity need management |

For example, two independent servers that both issue local ID `123` produce the same Base62 code. Snowflake separates their outputs through different node-ID fields, provided those node IDs are exclusively assigned. The database then stores one globally unique mapping for each successfully inserted code.

## Summary

Route creation requests through the **Load Balancer** to the **URL Shortener Service**, generate automatic codes with **Snowflake + full Base62 encoding**, and commit mappings to the **Database** before returning a short URL. Reserve custom aliases with the same atomic uniqueness rule. Resolve redirects through **Redis**, fall back to the database, validate expiry, and return **302 + Location**. Correct generation depends on node ownership and clock safety; cache capacity and durable storage determine practical scale.

**Recall order:** Clarify → Requirements → Estimate → Models/APIs → Creation flow → Redirect flow → Snowflake/Base62 → Scale/failures → Summarize.
