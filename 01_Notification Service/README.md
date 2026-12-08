![Notification System — High Level Design](Notification%20System.png)

# Notification Service

A notification service delivers messages from product services to users through **email, SMS, push, and in-app channels**. It separates a business event, such as an order being placed, from the slower work of applying preferences, rendering content, scheduling delivery, and communicating with providers.

This design follows the image: **Producer Services → Load Balancer / API Gateway → Notification Service → Notification Queue → Channel Processors → Providers**, supported by preferences, templates, scheduling, retries, and monitoring.

The image establishes the architecture. Traffic estimates, service targets, APIs, storage implementations, and detailed processing policies below are illustrative assumptions where the image leaves choices open.

## 1. Problem Clarification and Requirements

### Clarification questions asked by the candidate

1. **Which services produce notifications, and which channels are supported?**

   The diagram shows Order Service events such as order placed, Payment Service events such as payment success, and Auth Service events such as signup. Support email, SMS, push, and in-app delivery. Producers use one notification contract instead of integrating with each provider themselves.

2. **Does every event go to every channel?**

   No. Select channels according to event policy, available contact details, and user preferences. A payment confirmation might use email and in-app delivery, while a promotion might use only an opted-in email channel. Assume selected channels are independent deliveries; automatic fallback from email to SMS is outside the initial scope.

3. **Should requests wait until the user receives the message?**

   No. The queue provides asynchronous decoupling. Return acceptance after work is durably queued or a future task is durably scheduled. This confirms responsibility for processing, not provider delivery or user receipt.

4. **How do opt-in settings and quiet hours affect delivery?**

   Fetch settings through the User Preference Service and Preferences DB. Suppress disallowed channels and defer eligible messages during quiet hours. Assume preferences are category-specific and include a timezone. Urgent-message exceptions require explicit product policy rather than a silent override.

5. **Do we support scheduling and cancellation?**

   The diagram includes a Scheduler Service and Schedule DB. Assume one-time future delivery, with cancellation while a task remains pending. Once provider submission has begun, cancellation cannot be guaranteed. Recurring campaigns and broadcast audience expansion are outside this design's initial scope.

6. **What delivery guarantee should we provide?**

   Use durable acceptance, at-least-once task processing, and idempotent handling where possible. Queue redelivery and ambiguous provider responses prevent an unconditional end-to-end exactly-once promise. Provider acceptance and confirmed delivery are separate states.

7. **What scale, latency, and ordering are required?**

   Assume 100M requests/day, 1.5 selected channels/request, and a 5× peak factor. Illustrative targets are below 200 ms p99 acceptance latency and below 5 seconds p99 from immediate acceptance to first provider submission under healthy load. Begin scheduled dispatch within 60 seconds of due time. These are goals, not provider delivery guarantees. Global ordering is unnecessary; add per-recipient ordering only for categories that need it.

**Clarified problem statement:** Build a distributed notification service that validates events, selects channels using preferences, renders templates, queues immediate work, and schedules future work. Independent channel workers deliver email, SMS, push, and in-app messages. Track outcomes, retry transient failures with exponential backoff, isolate exhausted failures in a DLQ, and recheck delivery eligibility after delays.

### Functional requirements — what it does

- **Accept events:** support the Order, Payment, and Auth producers through a common API.
- **Select channels:** apply event policy, contact availability, opt-in settings, and quiet hours.
- **Build content:** fetch a versioned template and render validated variables in the correct locale.
- **Schedule work:** persist future tasks and release them when due.
- **Deliver by channel:** use independent email, SMS, push, and in-app workers.
- **Recover failures:** retry eligible errors and retain exhausted or malformed tasks for investigation.
- **Track progress:** distinguish acceptance, suppression, scheduling, submission, delivery evidence, and failure.
- **Deduplicate work:** handle repeated requests and channel tasks within a documented retention period.

### Non-functional requirements — how well it works

- **Available ingestion:** illustrative 99.99% target; acknowledge success only after durable acceptance.
- **Fast internal processing:** meet the assumed acceptance and dispatch targets when dependencies and provider quotas permit.
- **Scalable workers:** scale stateless notification instances and channel workers independently.
- **Durable work:** recover accepted tasks after application restarts and recoverable infrastructure failures.
- **Controlled overload:** bound retries and prevent one channel's backlog from stopping others.
- **Observable outcomes:** distinguish queue delay, provider submission, confirmed delivery, and user engagement.

## 2. Back-of-the-Envelope Estimation / Traffic Estimation

**Assumptions:** 100M accepted requests/day, 1.5 channel tasks/request after policy selection, 5× peak traffic, and a 1 KB serialized task in decimal units. Retries add work beyond this baseline.

| Estimate | Calculation | Result |
| --- | --- | --- |
| Average ingestion | 100M ÷ 86,400 | ~1,157 requests/sec |
| Peak ingestion | 1,157 × 5 | ~5,787 requests/sec |
| Channel tasks/day | 100M × 1.5 | 150M tasks |
| Average task rate | 150M ÷ 86,400 | ~1,736 tasks/sec |
| Peak task rate | 1,736 × 5 | ~8,681 tasks/sec |
| Logical task payload/day | 150M × 1 KB | ~150 GB |
| Peak enqueue payload bandwidth | 8,681 × 1 KB | ~8.68 MB/sec |
| One hour of backlog at average rate | 150M ÷ 24 | 6.25M tasks / 6.25 GB payload |
| Thirty days of delivery records at 300 bytes/task | 150M × 30 × 300 bytes | ~1.35 TB logical data |

Bandwidth excludes protocol overhead, replication, dequeue traffic, and provider calls. With three broker copies, retaining one full day's baseline payload requires about 450 GB before overhead. Actual queue occupancy depends on processing speed and retention, rather than automatically equaling a day's traffic.

**Worker sizing example:** at an assumed 0.2-second average provider call and one call/task, peak demand requires about `8,681 × 0.2 ≈ 1,736` concurrent in-flight calls across channels. This is concurrency, not an instance count. One asynchronous worker process can manage multiple calls, while provider quotas cap useful throughput regardless of worker count.

If 10% of first attempts require exactly one extra attempt, 150M tasks become 165M attempts/day. Size retry capacity separately; an outage can create a much larger retry wave.

> **QNA:** Why estimate channel tasks instead of just events?
>
> One event can create an email delivery and an SMS delivery. Those are separate tasks with separate outcomes and retry streams. Queue, worker, and provider capacity depends on channel tasks.

## 3. Define Core Data Models and APIs

### Core models

These models capture the request, delivery permissions, content, and progress of each channel task.

| Model | Essential fields |
| --- | --- |
| Notification request | Notification ID, producer, producer event ID, recipient ID, category, variables, channels, schedule time, expiry |
| User preference | Recipient ID, category/channel opt-in, timezone, quiet hours, version |
| Template | Template ID, version, channel, locale, subject/body, required variables |
| Channel task | Task ID, notification ID, recipient ID, channel, template version, content/reference, expiry |
| Scheduled task | Schedule ID, notification ID, due time, status, claim lease, payload/reference |
| Delivery attempt | Task ID, attempt number, provider, provider message ID, status, error, timestamps |
| Idempotency record | Producer/request key, payload hash, notification ID, acceptance state, retention deadline |

**Illustrative producer request:**

```json
{
  "producerEventId": "payment_paid_987",
  "recipientId": "user_123",
  "category": "payment_confirmation",
  "channels": ["email", "in_app"],
  "templateId": "payment_confirmation",
  "locale": "en-IN",
  "variables": {
    "orderId": "order_456",
    "amount": "1499.00",
    "currency": "INR"
  },
  "scheduledAt": null,
  "expiresAt": "2026-10-25T00:00:00Z"
}
```

**Illustrative channel task:**

```text
notificationId: notif_123
channelTaskId: notif_123:user_123:email
channel: email
templateVersion: payment_confirmation:v3:en-IN
status: queued
attempt: 0
```

Reuse the task ID across retries. Email and in-app tasks need different identities so an email retry does not suppress a valid in-app delivery. The format is illustrative; enforce uniqueness rather than relying on informal concatenation.

**Storage choices:**

- **Preferences DB:** shown in the image. A relational implementation is an illustrative choice for structured settings, owned by the User Preference Service.
- **Schedule DB:** shown in the image. Durable due-time and status indexes support efficient claiming of scheduled tasks.
- **Template persistence:** the image shows a Template Service without a separate database. Versioned storage owned by that service is an implementation detail. Pin versions so retries do not unexpectedly change content.
- **Notification Queue:** Kafka, RabbitMQ, and SQS are alternatives in the image. This explanation chooses **SQS Standard** for immediate dispatch, with logical per-channel queues; it does not deploy all three brokers.
- **Delivery and idempotency persistence:** supporting service-owned storage, not a separately drawn component. Durable records support status queries, atomic deduplication, and in-app history. Monitoring logs alone cannot safely serve those purposes.

Choose retention according to replay and support needs. If tasks can be replayed for seven days, keeping duplicate-suppression records for one day leaves a six-day replay gap.

### Core APIs

These endpoint names are illustrative contracts rather than labels from the image.

| API / function | Purpose |
| --- | --- |
| `POST /internal/notifications` | Accept immediate or future notification work |
| `GET /internal/notifications/{id}` | Query acceptance and per-channel states |
| `PUT /users/{id}/notification-preferences` | Update authorized settings |
| `DELETE /internal/notifications/{id}/schedule` | Cancel a pending schedule |
| `POST /internal/provider-callbacks/{provider}` | Receive authenticated status events where supported |
| `GET /users/me/notifications` | Read the current user's persisted in-app inbox |

Return `202 Accepted` with a notification ID after durable enqueueing, durable scheduling, or the recoverable acceptance mechanism in Section 4.4. Invalid requests return `400`; unauthorized producers return `403`; reuse of a request key with a different payload returns `409`. A failure before durable acceptance returns a temporary error so the producer can retry with the same key.

For multi-channel requests, acceptance covers all selected tasks. A crash after enqueueing only email must not permanently lose the SMS task. Persist pending dispatch state or use an equivalent recoverable fan-out mechanism.

> **Interviewer:** Is 202 evidence that an email was delivered?
>
> **Candidate:** It confirms accepted work. Provider submission occurs later, and delivery confirmation depends on provider evidence. Mailbox acceptance also does not prove that a user opened the email.

## 4. High-Level Design and Component Details

### 4.1 Build the design from the base diagram

Start with **Producer Services → Load Balancer / API Gateway → Notification Service**. Attach preferences and templates to prepare content, and the scheduler to defer work. The queue feeds four channel processors, paired with their providers or client. Retry handling and monitoring support recovery and visibility.

```mermaid
flowchart LR
    O["Order Service"] --> G["Load Balancer / API Gateway"]
    P["Payment Service"] --> G
    A["Auth Service"] --> G
    G --> N["Notification Service"]
    N <--> U["User Preference Service"]
    U <--> PD["Preferences DB"]
    N <--> T["Template Service"]
    N <--> S["Scheduler Service"]
    S <--> SD["Schedule DB"]
    N -->|"Immediate or due work"| Q["Notification Queue"]
    Q --> E["Email Worker"]
    Q --> M["SMS Worker"]
    Q --> W["Push Worker"]
    Q --> I["In-App Worker"]
    E --> EP["Email Provider - e.g. SendGrid"]
    M --> MP["SMS Gateway - e.g. Twilio"]
    W --> WP["Push Provider - e.g. FCM / APNs"]
    I --> C["App / Web Client"]
    E -.-> R["Retry Queue / DLQ"]
    M -.-> R
    W -.-> R
    I -.-> R
    Q -.->|"Queue failures / redrive"| R
    Q -.-> L["Monitoring & Logs"]
    R -.-> L
```

The scheduler's bidirectional connection with the Notification Service is preserved: due tasks return through that service for dispatch. No scheduler-to-provider shortcut is introduced. Releasing retries back to the appropriate channel queue is implementation behavior, not another component in the image.

| Component | What it does |
| --- | --- |
| Producer Services | Submit order, payment, and signup events |
| Load Balancer / API Gateway | Authenticates, routes, and distributes ingestion |
| Notification Service | Validates requests, selects channels, and builds delivery tasks |
| User Preference Service | Resolves opt-in settings and quiet hours from Preferences DB |
| Template Service | Supplies versioned email, SMS, and push content; in-app formatting is a supporting choice |
| Scheduler Service | Stores future work and releases due tasks using Schedule DB |
| Notification Queue | Durably buffers tasks and decouples ingestion from delivery |
| Channel Processors | Independently consume email, SMS, push, and in-app work |
| Providers / App Client | Receive channel-specific submissions or in-app delivery |
| Retry Queue / DLQ | Holds recoverable failures or isolates exhausted/problematic tasks |
| Monitoring & Logs | Tracks progress, failures, metrics, and alerts |

### 4.2 Complete request flow — match the diagram's six steps

1. **Producer service sends notification event.** The Order, Payment, or Auth Service calls the gateway with a stable request key. The gateway selects a healthy Notification Service instance. Producer-side business persistence and event publication need their own recovery policy; this service cannot recover an event that was never submitted.

2. **Notification Service validates and enriches request.** Validate producer identity, recipient, category, variables, schedule time, and expiry. Resolve a stable notification ID. Repeated requests with the same key and payload recover or return the original acceptance result.

3. **Fetch user preferences and template.** Resolve permitted channels and quiet hours. Fetch templates for each selected channel and locale, validate variables, pin template versions, and build tasks. If no channel remains eligible, record suppression rather than contacting a provider.

4. **Immediate sends go to queue; scheduled sends go to Scheduler.** Publish immediate work durably or persist future work through the Scheduler Service. Quiet hours may defer otherwise immediate work. A due schedule returns for queue dispatch. Acknowledge acceptance only after a durable handoff or recoverable acceptance record exists.

5. **Channel workers consume and send via providers.** Email goes to Email Workers and an email provider; SMS to SMS Workers and a gateway; push to Push Workers and FCM/APNs; in-app to In-App Workers and the App / Web Client. Workers check expiry and current eligibility, claim tasks, apply provider limits, and submit through channel adapters.

6. **Status is logged; failures are retried or moved to DLQ.** Persist the attempt result and provider reference. Retry eligible failures with bounded backoff. Record permanent failures; isolate exhausted or malformed tasks when investigation is needed. Acknowledge the original queue task only after its outcome or next durable handoff is safely recorded.

### 4.3 Preferences, templates, and channel selection

Separate **requested channels** from **allowed channels**. A producer can request email and SMS while preferences permit only email. Preference checks determine the task list rather than merely decorate the content.

For a user in `Asia/Kolkata` with quiet hours from 22:00 to 08:00, an eligible message requested at 23:30 is deferred until 08:00 local time the next day. Store the due timestamp in UTC while retaining the timezone needed to interpret policy. If the message expires before delivery becomes eligible, suppress it. Other timezones may have daylight-saving changes, so use timezone-aware calculations.

Fetch preferences when building work and **recheck shortly before provider submission**, especially after scheduling or retries. A user can opt out while a task waits. A final check reduces stale decisions but cannot revoke a provider call already in flight; document that boundary.

Cache immutable template versions and cautiously cache preferences to reduce dependency load. Bound preference staleness through a short TTL or update invalidation. If preferences are unavailable, defer affected work rather than treating missing data as consent.

> **QNA:** Why pin the template version but refresh preferences?
>
> A retry should preserve the intended content, while a later opt-out should still influence eligibility. Content stability and current delivery permission solve different problems.

### 4.4 Durable acceptance and idempotent processing

Queue redelivery is expected under this broker model. SQS Standard documents that a message may be received more than once and applications must handle repeats safely. See [SQS at-least-once delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html).

Use two identities:

- **Producer request key:** deduplicates repeated submission of a business event within the producer's namespace.
- **Channel task ID:** independently tracks one recipient/channel delivery and stays stable across retries.

A key alone is insufficient without acceptance state. If a service writes “accepted” and crashes before enqueueing, returning that record on retry can silently lose work. If it enqueues first and crashes before recording acceptance, the retry can enqueue again.

**Supporting implementation choice:** persist the accepted request and pending channel tasks in one database transaction, then publish through a recoverable outbox dispatcher within the service. This expands the image's Notification Service → Queue handoff without introducing another primary service. The [transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) handles the database/message dual-write boundary; duplicate handling remains necessary downstream.

At the worker, atomically claim a task with a lease to avoid two workers intentionally processing it together. Persist terminal outcomes and skip completed tasks on redelivery. Set the queue visibility timeout to cover expected processing and extend it when needed. Lease expiry requires ownership checks; a lease is not an end-to-end exactly-once guarantee.

**The difficult failure:** the SMS provider accepts a request, but the worker crashes before persisting success. On redelivery, local state cannot reveal whether the SMS was sent. Reuse a provider idempotency key where supported, or reconcile using a stable provider reference. Without provider support, choose a documented duplicate-versus-loss policy for ambiguous attempts and preserve the uncertainty in status reporting.

```text
accepted → scheduled OR queued
queued → processing → submitted → delivered (if confirmed)
processing → retry_wait → queued
processing → failed_permanent OR dead_lettered
accepted / scheduled / queued → suppressed OR expired
```

These are conceptual transitions. Suppression can also occur during retries. Track individual attempt results separately from the channel's overall outcome. Deduplicate provider callbacks and avoid moving confirmed delivery backward because an older failure event arrives late.

### 4.5 Scheduled delivery and quiet-hour deferral

Keep future work in the Schedule DB instead of sleeping inside a worker. Index pending tasks by due time. Multiple scheduler instances claim batches atomically with expiring leases so a crashed instance does not permanently own work.

After claiming a due task, publish through the durable dispatch mechanism and mark the schedule released. A crash between publication and completion can repeat publication; stable task IDs make that recoverable. A crash before publication must leave recoverable pending work. Do not mark a schedule complete before dispatch is durable.

Cancellation succeeds only if it wins the state transition before dispatch begins. A provider submission already in progress cannot reliably be recalled.

A separate scheduler remains useful even when a broker has delay features. For the selected SQS example, native queue delays are limited to 15 minutes; the image's Schedule DB supports longer-lived future work. See [SQS delay queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-delay-queues.html). The design retains the pictured Scheduler Service rather than requiring another scheduling product.

### 4.6 Independent channel workers and provider limits

The image's single Notification Queue is a logical boundary. Implement channel-specific queues or equivalent routing so competing workers do not randomly consume unsupported task types. Scale worker pools using each channel's queue age, throughput, and provider quota.

| Channel | Worker responsibility | Meaning of initial success |
| --- | --- | --- |
| Email | Render email fields and call the email provider | Provider accepted the message; mailbox delivery may be reported later |
| SMS | Format the SMS and call the gateway | Gateway accepted submission; final delivery can differ |
| Push | Resolve a valid device token and call FCM/APNs | Provider accepted the request; device receipt or display is not guaranteed |
| In-app | Persist a deduplicated inbox item and notify online clients | Inbox item exists; display and read status are separate |

For in-app delivery, the worker-to-client arrow does not specify transport or persistence. Assume a durable inbox in service-owned storage, plus a WebSocket/SSE signal for online clients and an API fetch on reconnect. These are supporting implementation choices. An offline user should not lose a notification because no live socket existed.

Limit concurrency and request rate per provider/account. More workers cannot overcome a contracted provider quota. If time-sensitive traffic must bypass large promotional backlogs, use logical priority lanes with reserved capacity. Strict priority alone can starve lower-priority work.

### 4.7 Retry queue, exponential backoff, and DLQ

The image combines **Retry Queue / DLQ** into one box, but they serve different purposes. Retries wait for another eligible attempt; a DLQ isolates work that needs investigation or controlled replay.

| Outcome | Action | Reason |
| --- | --- | --- |
| Temporary provider error or throttling | Retry with backoff and provider retry guidance | Immediate repetition can worsen overload |
| Ambiguous timeout | Reconcile or retry with provider idempotency where available | Submission may already have succeeded |
| Invalid destination or expired device token | Record permanent failure; update contact validity where appropriate | Unchanged input is unlikely to succeed |
| Malformed task or missing template variable | Quarantine for investigation | Repeating cannot repair the payload |
| Opt-out or expired notification | Suppress or expire | Delivery is no longer eligible |
| Retry budget exhausted | Move to DLQ with error context | Stop repeated load while preserving diagnosis |

**Illustrative retry policy:** one initial attempt plus at most five retries, bounded by notification expiry. For retry number `n`, starting at zero:

```text
delay_ceiling = min(300 seconds, 2 seconds × 2^n)
actual_delay = random value between 0 and delay_ceiling
```

The first five ceilings are 2, 4, 8, 16, and 32 seconds. The cap applies if the configured budget grows. Jitter spreads retries over time. Provider-requested retry timing can require a longer wait; if this exceeds message expiry, stop instead of delivering stale content.

Use broker-native redrive or a durable failure handoff so a crash cannot erase work during transfer. A duplicate transfer retains the same task ID. The selected SQS implementation supports configured receive-count thresholds and controlled redrive; see [SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html). Define how application-level retry counts relate to broker receives, since a worker crash can cause a receive without a new provider call.

A DLQ is not an automatic success path. Alert on arrivals, diagnose the cause, fix it, and replay a bounded batch after checking expiry and preferences. Retain completed-task deduplication state so replay does not repeat known successful deliveries.

## 5. Address Scale, Failures, and Trade-offs

Replication, leases, admission limits, and persistence policies below are supporting choices for operating the image's components.

| Concern | Simple approach | Trade-off |
| --- | --- | --- |
| Traffic burst | Buffer in the queue and scale channel workers | Queue age increases when arrivals exceed capacity |
| One slow provider | Isolate its worker pool and limit calls | That channel falls behind while others continue |
| Notification instance failure | Route to healthy stateless instances | In-flight work still needs durable recovery |
| Queue unavailable | Recover from durable pending dispatch; reject if no durable path exists | Accepted work may wait longer |
| Preference lookup unavailable | Defer affected messages | Latency increases rather than guessing permission |
| Template Service unavailable | Use valid pinned cached templates or defer | New templates may remain unavailable |
| Worker crash | Queue redelivery, leases, and stable task IDs | External submission may remain ambiguous |
| Scheduler crash | Recover claims after lease expiry | Some schedules become late |
| Poison task | Bound attempts and isolate in DLQ | Repair or operator intervention is required |
| Multiple regions | Replicate accepted work and enforce dispatch ownership | Failover can create repeats without fencing |

**Backlog recovery:** suppose an SMS lane receives 1,000 tasks/sec and its provider is unavailable for ten minutes. It accumulates 600,000 tasks. If recovery capacity is 1,500/sec while arrivals remain 1,000/sec, net drain is 500/sec and clearance takes 20 minutes. Remove expired work without sending. The queue absorbs an outage; it does not guarantee prompt delivery or infinite storage.

**Failures before acceptance:** success requires a durable request or schedule. An outbox can keep acceptance available during a short broker outage, but pending-dispatch storage also has finite capacity. Apply admission limits when storage or recovery is threatened, with explicit policy for urgent versus lower-priority categories.

**Ordering:** default queues and retries can reorder messages. For categories needing per-user order, choose suitable queue semantics and recipient/group keys, accepting reduced parallelism and blocking behind failed work. Strict ordering, retries, and DLQ removal need one combined policy; global ordering does not follow from the general queue drawing.

**Delivery tracking:** persist internal transitions and ingest provider callbacks where supported. Verify callback authenticity, deduplicate events, and correlate provider message IDs. Provider acceptance, final delivery, and user read/open events are different observations. Keep sensitive addresses, device tokens, and message bodies out of broad operational logs; use IDs and access-controlled references.

> **Interviewer:** Can every accepted notification reach its user exactly once?
>
> **Candidate:** We can durably accept and retry eligible work, suppress known repeats, and reconcile provider outcomes where supported. We cannot guarantee device reachability or include an external provider in our local database transaction. The contract distinguishes accepted work, submission, delivery evidence, and uncertainty.

**Monitor:** acceptance latency/errors; queue depth and oldest-task age per channel; enqueue/consume rates; scheduler lateness; pending-dispatch age; retry rates; DLQ arrivals and age; provider latency, throttling, and errors; preference/template failures; suppressed/expired counts; duplicate-task skips; and submitted-to-delivered conversion where evidence exists. Alert on time-sensitive queue age rather than total depth alone.

## Synchronous vs Asynchronous Notification Delivery

| Area | Synchronous provider calls from producers | Asynchronous design in the image |
| --- | --- | --- |
| Producer latency | Includes provider response time | Includes validation and durable acceptance |
| Provider outage | Can delay or fail the business request | Accepted work waits for recovery within expiry policy |
| Traffic spikes | Immediately hit provider capacity | Queue buffers work while workers respect limits |
| Multiple channels | Producers coordinate integrations | Notification Service and workers centralize routing |
| Retry handling | Reimplemented in product services | Shared retry, expiry, DLQ, and tracking policies |
| Timing | Immediate when dependencies are healthy | Eventual processing with measurable queue delay |
| Complexity | Simple initially, coupled to providers | More components and explicit delivery states |

For example, the Payment Service should not hold a completed payment response open while an SMS gateway times out. It submits a stable event and receives durable acceptance. Email and SMS then progress independently, without repeating the payment transaction to retry a notification.

## Summary

Accept producer events through the **Load Balancer / API Gateway**, use the **Notification Service** to apply preferences and templates, and queue immediate work. Persist future tasks through the **Scheduler Service and Schedule DB**. Deliver through independent **email, SMS, push, and in-app workers**, record outcomes, retry transient errors with backoff, and isolate exhausted work in the **DLQ**. Durable handoffs and stable task IDs support recovery; external provider behavior determines the limits of end-to-end guarantees.

**Recall order:** Clarify → Requirements → Estimate → Models/APIs → Request flow → Preferences/templates → Scheduling → Channel workers → Idempotency/retries → Scale/failures → Summarize.
