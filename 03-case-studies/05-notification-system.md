# Notification system

> A notification system takes "tell this user about this event" from other services and turns it into a mobile push, SMS, email or in-app message, while respecting the user's preferences, never sending the same thing twice, keeping urgent messages fast when a marketing blast is running, and surviving outages at external providers.

## Requirements

### Functional

- Internal services request notifications through an API or by publishing events.
- Channels: mobile push (iOS and Android), SMS, email, and in-app (a bell icon inbox).
- Templates with variables and localisation ("Your order {order_id} has shipped" in the user's language).
- User preferences: opt in or out per category (security, orders, marketing) and per channel.
- Quiet hours in the user's time zone, with exceptions for critical messages.
- Priorities: a login code must not wait behind a 10-million-user campaign.
- Scheduled sends and bulk campaigns.
- Delivery tracking: queued, sent, delivered, opened, failed.

### Non-functional

- **Fast for critical messages**: one-time passwords (OTPs) and security alerts sent within a few seconds.
- **At-least-once processing, no visible duplicates**: never lose a notification, and dedupe so users do not get the same one twice.
- **High throughput** for campaigns.
- **Provider independence**: an outage at one SMS or email provider should not stop delivery.
- **Auditable**: you can answer "did we send this user that message, and when?"

## Capacity estimate

All numbers are estimates.

| Quantity | Arithmetic | Result |
|---|---|---|
| Notifications per day | assumption | 50 million |
| Split | push 35M, email 10M, in-app 3M, SMS 2M | |
| Average rate | 50M / 86,400 | ~600/s |
| Campaign burst | 10M recipients in 30 minutes | ~5,500/s |
| Critical traffic (OTP, security) | ~2% of volume | ~12/s, but latency-sensitive |
| Log record per notification | metadata + rendered payload | ~1 KB |
| Log storage per day | 50M x 1 KB | ~50 GB |
| Log storage, 90 days | 50 GB x 90 | ~4.5 TB |

Throughput is moderate. The hard parts are isolation between priorities, correctness of retries and dedup, and dependence on external providers that have their own rate limits.

## API

```text
POST /v1/notifications
     Idempotency-Key: order-shipped:ord_123:user_42
     {"user_id": "user_42", "template_id": "order_shipped", "category": "orders",
      "priority": "high", "data": {"order_id": "ord_123", "eta": "Friday"},
      "channels": ["push", "email"], "send_at": null}
     202 {"notification_id": "ntf_9f2c", "status": "queued"}

GET  /v1/notifications/{id}                        status per channel
GET  /v1/users/{id}/preferences                    PUT to update
GET  /v1/inbox?cursor=...                          in-app notifications for the current user
POST /v1/campaigns                                 audience query + template + schedule
POST /v1/providers/{name}/callbacks                delivery webhooks from providers
```

The API returns 202 Accepted, because sending happens asynchronously. Callers describe what happened (template plus data); the notification system decides how and when to tell the user.

## Data model

| Table | Key columns | Purpose |
|---|---|---|
| `templates` | `template_id`, `version`, `channel`, `locale`, `subject`, `body` | Versioned content with placeholders |
| `user_preferences` | `user_id`, `category`, `channel`, `enabled` | Opt-in and opt-out |
| `user_settings` | `user_id`, `timezone`, `quiet_start`, `quiet_end`, `locale` | Quiet hours and language |
| `device_tokens` | `user_id`, `device_id`, `platform`, `token`, `last_seen_at` | Push targets |
| `notifications` | `notification_id`, `idempotency_key` (unique), `user_id`, `category`, `priority`, `status`, `created_at` | One row per logical notification |
| `delivery_attempts` | `notification_id`, `channel`, `attempt`, `provider`, `provider_message_id`, `status`, `error` | One row per try per channel |
| `inbox` | `user_id`, `created_at`, `notification_id`, `read_at` | In-app feed, partitioned by user |

Contact details (phone, email) stay in the user service. The notification system fetches them at send time so a changed email address is always respected.

## High-level design

```mermaid
flowchart LR
    SVC["Product services"] --> API["Notification API"]
    CAMP["Campaign scheduler"] --> API
    API --> DEDUP[("Idempotency store")]
    API --> QC["Queue: critical"]
    API --> QH["Queue: high"]
    API --> QL["Queue: bulk"]
    QC --> RT["Router"]
    QH --> RT
    QL --> RT
    RT --> PREF[("Preferences and settings")]
    RT --> TPL["Template renderer"]
    RT --> URL["Per-user rate limiter"]
    RT --> PQ["Push queue"]
    RT --> SQ["SMS queue"]
    RT --> EQ["Email queue"]
    RT --> IA["In-app writer"]
    PQ --> PW["Push workers"]
    SQ --> SW["SMS workers"]
    EQ --> EW["Email workers"]
    PW --> APNS["APNs and FCM"]
    SW --> SMS1["SMS provider A"]
    SW -.->|"failover"| SMS2["SMS provider B"]
    EW --> ESP["Email provider"]
    APNS -.->|"callbacks"| TRK["Tracking service"]
    SMS1 -.->|"callbacks"| TRK
    ESP -.->|"callbacks"| TRK
```

1. **API** validates the request, records the idempotency key, writes the `notifications` row, and enqueues by priority.
2. **Router** loads preferences and settings, applies quiet hours and per-user limits, picks channels, renders the template per channel and locale, and enqueues one job per channel.
3. **Channel workers** call providers, record attempts, retry or fail over, and handle permanent errors (for example, deleting an invalid push token).
4. **Tracking service** receives provider callbacks (delivered, bounced, opened) and updates status.

Each channel has its own queue and workers because providers differ in speed, rate limits and failure modes. A slow email provider should not hold up push.

## Deep dives

### 1. Preferences, quiet hours, and per-user limits

Evaluate preferences **at send time**, not when the request arrives. A campaign scheduled for tomorrow must respect an opt-out made tonight.

Rules, in order:

1. **Category rules first.** Security and legally required messages (password reset, OTP, fraud alerts) are not opt-out-able in most products. Marketing is opt-in, and in many countries the law requires consent and an unsubscribe link for email.
2. **Channel preferences.** The user might want order updates by push but not by email.
3. **Quiet hours** in the user's time zone. Non-critical messages are deferred to the end of the quiet window, not dropped. Critical messages bypass quiet hours.
4. **Per-user frequency caps**, such as at most three marketing pushes per day. Excess messages are dropped or rolled into a digest ("5 updates from your groups").

A runnable sketch of the decision:

```python
from dataclasses import dataclass
from datetime import datetime, time, timedelta
from zoneinfo import ZoneInfo


@dataclass
class Settings:
    timezone: str
    quiet_start: time            # e.g. 22:00
    quiet_end: time              # e.g. 07:00
    disabled: set[tuple[str, str]]   # (category, channel) pairs the user turned off


CRITICAL = {"security", "otp"}


def in_quiet_hours(local: time, start: time, end: time) -> bool:
    if start <= end:
        return start <= local < end
    return local >= start or local < end      # window crosses midnight


def plan(category: str, channels: list[str], s: Settings,
         now_utc: datetime) -> tuple[list[str], datetime]:
    """Return the channels to use and when to send (UTC)."""
    allowed = [c for c in channels
               if category in CRITICAL or (category, c) not in s.disabled]
    local_now = now_utc.astimezone(ZoneInfo(s.timezone))
    if category in CRITICAL or not in_quiet_hours(local_now.time(), s.quiet_start, s.quiet_end):
        return allowed, now_utc
    send_local = local_now.replace(hour=s.quiet_end.hour, minute=s.quiet_end.minute,
                                   second=0, microsecond=0)
    if send_local <= local_now:
        send_local += timedelta(days=1)
    return allowed, send_local.astimezone(ZoneInfo("UTC"))


if __name__ == "__main__":
    s = Settings("Asia/Kolkata", time(22, 0), time(7, 0), {("marketing", "email")})
    now = datetime(2026, 12, 16, 18, 30, tzinfo=ZoneInfo("UTC"))   # 00:00 in Kolkata
    print(plan("marketing", ["push", "email"], s, now))  # (['push'], 01:30 UTC next day)
    print(plan("otp", ["sms"], s, now))                  # (['sms'], now)
```

The arithmetic happens in local wall-clock time and is converted to UTC only at the end, which is what makes daylight-saving changes come out right. A `quiet_end` that falls inside a daylight-saving gap (a local time that does not exist that day) needs extra handling in production code.

### 2. Priority isolation

If OTPs and a 10-million-recipient campaign share one queue, the OTP waits behind the campaign. Users then cannot log in. The fix is structural:

- **Separate queues per priority** (critical, high, bulk), each with its own consumers. Critical consumers are never busy with bulk work.
- **Reserve provider capacity.** If your SMS provider allows 500 messages/s, cap bulk SMS at, say, 300/s so transactional messages always have headroom.
- **Throttle campaigns at the source.** The campaign scheduler releases recipients at a controlled rate rather than enqueuing 10 million jobs at once, which also lets you pause a campaign that turns out to be wrong.

Within a priority, a single noisy internal service can still starve others. Per-caller quotas at the API fix that.

### 3. Retries, dedup, and provider failover

Every hop is at-least-once: the API may be called twice, a queue may redeliver, a worker may crash after the provider accepted the message. Dedup happens at three levels:

| Level | Mechanism |
|---|---|
| Request | `Idempotency-Key` with a unique constraint; a repeat returns the existing `notification_id` |
| Channel job | key `notification_id + channel`; workers check-and-set in Redis (`SET key 1 NX EX 86400`) before calling the provider |
| Provider | pass your ID as the provider's idempotency or reference field where the provider supports it |

The middle level has a gap: if the worker sets the key, calls the provider, and crashes before recording success, a retry sees the key and does nothing, so the outcome is unknown. Record the attempt as `sending` before the call and let a reconciler query the provider for anything stuck in `sending`. For most notifications, a rare duplicate is acceptable; for OTP SMS, a duplicate is harmless (same code); for payments-related messages, look up status before resending.

**Retries.** Classify errors:

- **Retryable**: timeouts, 5xx responses, 429 from the provider. Retry with exponential backoff and jitter (for example 1 s, 2 s, 4 s ... capped), up to a time budget that depends on priority. An OTP older than five minutes is useless, so stop and give up rather than deliver it late.
- **Permanent**: invalid push token (delete the token), hard email bounce (mark the address undeliverable), unsubscribed number. Never retry these.
- After the budget runs out, move the job to a dead-letter queue (a queue for messages that could not be processed) for inspection.

**Provider failover.** Keep two providers for critical channels (especially SMS). Track each provider's success rate and latency over a sliding window. A circuit breaker opens when errors spike and routes traffic to the backup. The risk: provider A may have accepted a message that timed out, so failing over can send it twice. That is acceptable for an OTP and is the reason failover is usually limited to critical, short-lived messages.

### 4. Tracking delivery

```mermaid
stateDiagram-v2
    state "Queued" as Queued
    state "Suppressed" as Suppressed
    state "Deferred" as Deferred
    state "Sending" as Sending
    state "Sent to provider" as Sent
    state "Delivered" as Delivered
    state "Opened" as Opened
    state "Failed" as Failed
    [*] --> Queued
    Queued --> Suppressed : opted out or capped
    Queued --> Deferred : quiet hours
    Deferred --> Queued : window ends
    Queued --> Sending : worker picks up
    Sending --> Sent : provider accepted
    Sending --> Queued : retryable error
    Sending --> Failed : permanent error or budget spent
    Sent --> Delivered : provider callback
    Sent --> Failed : bounce callback
    Delivered --> Opened : open or click event
    Suppressed --> [*]
    Failed --> [*]
    Opened --> [*]
```

- "Sent" means the provider accepted it. "Delivered" comes later from a provider callback (SMS delivery reports, email delivery events). Push providers generally confirm acceptance, not display; the app reports "received" and "opened" itself.
- Email opens are tracked with a tiny image in the email and clicks with redirect links; both are unreliable because mail clients block or prefetch images.
- Provider callbacks arrive out of order and more than once. Apply them through the state machine, ignoring transitions that move backwards (a late "sent" after "delivered").
- Store tracking events in an append-only log and aggregate them for dashboards (delivery rate per provider, bounce rate per template). A sudden drop in delivery rate for one provider is often the first sign of an outage.

## Scaling and failure handling

- **Queues** are partitioned (for example Kafka topics with many partitions, or a managed queue). Workers scale horizontally per channel.
- **Provider rate limits** are enforced by a shared token bucket per provider account, so 50 workers together never exceed the provider's limit and get throttled.
- **Template rendering** errors (missing variable) fail the job permanently and alert the template owner; they should be caught earlier by validating templates against sample data at publish time.
- **Stale push tokens** pile up as users uninstall apps. Delete tokens on "unregistered" errors and expire tokens not seen for months.
- **In-app inbox** is a write per notification into a per-user partition; reads are by user and time, a natural fit for a wide-column store.
- **Region outage**: queues and the idempotency store are replicated; on failover, a few in-flight messages may be sent twice, which the design already tolerates.

## Trade-offs

| Decision | Option A | Option B | Usual choice |
|---|---|---|---|
| Preference check | At enqueue (simpler) | At send time (respects late changes) | At send time |
| Queues | One shared queue | Per priority and per channel | Separate queues |
| Delivery guarantee | At-most-once (no duplicates, may lose) | At-least-once with dedup | At-least-once with dedup |
| Provider strategy | Single provider (simple) | Multi-provider failover (resilient, duplicate risk) | Multi-provider for SMS and critical email |
| Quiet hours | Drop | Defer | Defer, except for marketing that has gone stale |

## Common mistakes

- One queue for everything, so campaigns delay login codes.
- Checking preferences when a campaign is scheduled rather than when each message is sent.
- Retrying permanent errors forever, or never deleting dead push tokens.
- Treating "provider accepted" as "delivered".
- No idempotency key, so a caller's retry sends two emails.
- Storing quiet hours in UTC instead of the user's time zone.
- Calling providers directly from product services, scattering preferences and rate limits across the codebase.

## Interview angle

Clarify channels, priorities and scale, then draw the pipeline: API, priority queues, router, channel queues, providers, tracking. Spend depth on priority isolation and dedup.

- **How do you stop a campaign from delaying OTPs?** Separate queues and consumers per priority, reserved provider capacity for critical traffic, and campaigns released at a controlled rate.
- **How do you avoid sending a notification twice?** Idempotency keys at the API, a per-channel dedup key at workers, and provider-side references, accepting that a crash at exactly the wrong moment can still duplicate.
- **An SMS provider goes down. What happens?** The circuit breaker sees the error rate and routes critical SMS to the backup provider. Bulk SMS waits and retries.
- **How do you handle time zones and quiet hours?** Store the user's IANA time zone, evaluate in local time at send time, defer non-critical messages to the end of the window.
- **How do you know if a message was delivered?** Provider callbacks for SMS and email, app-reported receipts for push, all funnelled into one state machine per notification.

## Related notes

- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Reliability patterns](../01-fundamentals/11-reliability-patterns.md)
- [Observability](../01-fundamentals/12-observability.md)
- [Behavioral patterns](../02-design-patterns/04-behavioral-patterns.md)
- [Rate limiter](02-rate-limiter.md)
- [Chat system](03-chat-system.md)
- [Distributed job scheduler](09-distributed-job-scheduler.md)
