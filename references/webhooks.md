# Webhooks

Receive verification results in real time via HTTP POST instead of polling. Set a webhook by passing a `url` (and/or `url_finished` for bulk tasks) parameter when creating a verification request.

## Delivery behavior

- Payloads are JSON, sent via HTTP POST to your URL exactly as given. Query parameters are kept, so you can add your own token to the URL to check that a request comes from BounceBan.
- Requests are **not signed**, and custom headers are not supported.
- Every request has these headers: `Content-Type: application/json`, `User-Agent: BounceBan/Webhook, https://bounceban.com`, and `Event-Type` (the event type, see below).
- Only HTTP **`200`** counts as delivered. Any other status (including `201` and `204`), no response within **15 seconds**, or a connection error counts as a failure.
- Retries: a failed event is sent again 2-6 seconds later. If that also fails, it is queued and sent up to 2 more times, usually within about 5 minutes. At most **4 attempts** in total; after that the event is dropped.
- No retries when your URL returns `404` or its domain does not resolve. For the per-email `url` of a bulk task, the remaining per-email events of that task may also stop being sent.
- An event can arrive more than once (for example when your server takes longer than 15 seconds to answer) - handle duplicates.
- Missed events: fetch results with `GET /v1/verify/single/status` (single) or `GET /v1/verify/bulk/status` and `GET /v1/verify/bulk/dump` (bulk).
- For high volume, make sure your webhook server can handle the traffic. Tunneling tools like ngrok often fail under load; for testing try https://typedwebhook.tools/ instead (not affiliated).

## Event types

| `event-type` header | Trigger | Set via |
| --- | --- | --- |
| `single.email_verification_finished` | A single email verification finished | `url` on `/v1/verify/single` (standard or waterfall) |
| `bulk.email_verification_finished` | One email in a bulk task finished | `url` on `/v1/verify/bulk` or `/v1/verify/bulk/file` |
| `bulk.task_finished` | A whole bulk task finished | `url_finished` on `/v1/verify/bulk` or `/v1/verify/bulk/file` |

## Payload: `single.email_verification_finished`

A single JSON object:

```json
{
  "id": "502abcde",
  "status": "success",
  "email": "dev@bounceban.com",
  "result": "deliverable",
  "score": 99,
  "is_disposable": false,
  "is_accept_all": false,
  "is_role": true,
  "is_free": false,
  "mx_records": ["alt1.aspmx.l.google.com", "aspmx.l.google.com"],
  "smtp_provider": "Google",
  "mode": "regular",
  "verify_at": "2022-11-16T07:21:24.943Z",
  "credits_consumed": 1.0,
  "credits_remaining": 375214.0
}
```

## Payload: `bulk.email_verification_finished`

A JSON **array** (one event per verified email):

```json
[
  {
    "task_id": "68b167c5d10abc82d391f13f",
    "status": "success",
    "email": "dev@bounceban.com",
    "result": "deliverable",
    "score": 99,
    "is_disposable": false,
    "is_accept_all": false,
    "is_role": true,
    "is_free": false,
    "mx_records": ["alt1.aspmx.l.google.com", "aspmx.l.google.com"],
    "smtp_provider": "Google",
    "verify_at": "2022-11-16T07:21:24.943Z"
  }
]
```

## Payload: `bulk.task_finished`

```json
{
  "id": "68b167c5d10abc82d391f13f",
  "status": "finished",
  "total_count": 2,
  "pushed_count": 2,
  "deliverable_count": 0,
  "risky_count": 2,
  "undeliverable_count": 0,
  "unknown_count": 0,
  "catchall_count": 2,
  "credits_consumed": 2.0,
  "credits_remaining": 1483505.176
}
```

For a task stopped via `POST /v1/verify/bulk/stop` (or the web app), `status` is still `finished` and two extra fields are included:

| Field | Type | Description |
| --- | --- | --- |
| `stopped` | boolean | `true`. |
| `not_verified_count` | integer | Emails that got no result (not submitted, or given up when the task was stopped). Their credits are refunded. |

Example payload of a stopped task:

```json
{
  "id": "68b167c5d10abc82d391f13f",
  "status": "finished",
  "stopped": true,
  "total_count": 1933,
  "not_verified_count": 37676,
  "pushed_count": 1933,
  "deliverable_count": 1749,
  "risky_count": 5,
  "undeliverable_count": 179,
  "unknown_count": 0,
  "catchall_count": 667,
  "credits_consumed": 1933.0,
  "credits_remaining": 99104.0
}
```

A stopped task sends this event as soon as all emails still being verified finish, or 60 seconds after the stop request, whichever comes first.
