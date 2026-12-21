# Bulk Verification

Verify a list of emails as an asynchronous task. Typical flow:

1. Create a task: `POST /v1/verify/bulk` (JSON list) or `POST /v1/verify/bulk/file` (CSV upload) -> returns task `id`.
2. Track progress: `GET /v1/verify/bulk/status` (or `url_finished` webhook).
3. Get results: `GET /v1/verify/bulk/dump` (JSON), `POST /v1/verify/bulk/emails` (specific emails), or `POST /v1/verify/bulk/export` (CSV download link).
4. Optionally stop a running task: `POST /v1/verify/bulk/stop`, or delete a finished one: `POST /v1/verify/bulk/destroy`.

All endpoints use base URL `https://api.bounceban.com` and the `Authorization: YOUR_API_KEY` header.

---

## Create bulk task from a list of emails

```
POST https://api.bounceban.com/v1/verify/bulk
Content-Type: application/json
```

Recommended max: **500,000 emails per task** (contact support for more). A dynamic soft limit applies to concurrent verifying emails per account. An account can have up to **200 active bulk tasks** by default; creating more returns `429`.

### Body parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `emails` | string[] | Yes | Emails to verify. |
| `name` | string | No | Task name; auto-generated if omitted. |
| `url` | string | No | Webhook URL - one event per verified email. Header: `event-type: bulk.email_verification_finished`. |
| `url_finished` | string | No | Webhook URL - one event when the whole task finishes. Header: `event-type: bulk.task_finished`. |
| `mode` | string | No | `regular` (default) or `deepverify`, applied to all emails. |
| `greylisting_bypass` | string | No | `auto` (default), `speed` (~1 min retry delay; small/time-sensitive lists; more `risky` flags), or `robust` (~5 min retry delay; large lists; fewer `risky` flags). |
| `disable_catchall_verify` | string | No | `0` (default) or `1`. When `1`, catch-all/SEG-protected emails return `unknown`, `score: -1`, cost 0 credits. |

### Example request

```bash
curl -X POST "https://api.bounceban.com/v1/verify/bulk" \
  -H "Authorization: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"emails": ["dev@bounceban.com", "support@bounceban.com"]}'
```

### Example response (200)

```json
{ "id": "6374973d2307debafb85a58d", "credits_remaining": 14973 }
```

---

## Create bulk task from a CSV file

```
POST https://api.bounceban.com/v1/verify/bulk/file
Content-Type: multipart/form-data
```

Max file size **25 MB**. The file may contain multiple columns; one column is used for emails. All original columns are preserved in exports.

Credits:

- On upload, BounceBan only checks that your credits (and the API key's quota) cover the emails found in the file.
- Credits are charged after the file is imported, for the valid unique emails in it, as a whole.
- If credits or the key's quota are not enough at that point, the whole task is canceled and deleted without charging: no `bulk.task_finished` event is sent, the account gets an email, and the task ID returns `400` from then on.
- Right after a task is canceled for insufficient credits, new uploads may be rejected with `403` for a few minutes.

### Form parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | No | Task name; defaults to the file name. |
| `email_column` | integer | No | Zero-based index of the email column. If omitted, auto-detected from the first 6 rows; an error is returned if emails are found in multiple columns. |
| `mode_column` | integer | No | Zero-based index of a column with per-email DeepVerify settings. Values `deepverify`, `yes`, `y`, `1`, `true` enable DeepVerify for that row. |
| `greylisting_bypass` | string | No | `auto` / `speed` / `robust` - same as above. |
| `url` | string | No | Per-email webhook. Header: `event-type: bulk.email_verification_finished`. |
| `url_finished` | string | No | Task-finished webhook. Header: `event-type: bulk.task_finished`. |
| `disable_catchall_verify` | string | No | `0` (default) or `1`. |
| `file` | binary | Yes | CSV file. **Must be the LAST field in the multipart form**, otherwise other fields (e.g. `url_finished`) may not work. |

### Example request

```bash
curl -X POST "https://api.bounceban.com/v1/verify/bulk/file" \
  -H "Authorization: YOUR_API_KEY" \
  -F "name=My import" \
  -F "email_column=0" \
  -F "file=@emails.csv"
```

### Example response (200)

```json
{ "id": "6374973d2307debafb85a58d", "credits_remaining": 14973 }
```

---

## Get bulk task status

```
GET https://api.bounceban.com/v1/verify/bulk/status?id=TASK_ID
```

### Response fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Task ID. |
| `status` | string | `importing` -> `verifying` -> `finished`. |
| `total_count` | integer | Emails to verify (importing/verifying) or verified (finished). |
| `finished_count` | integer | Emails imported (importing) or verified (verifying). |
| `pushed_count` | integer | Webhook events delivered (if a webhook was set). |
| `deliverable_count` / `undeliverable_count` / `risky_count` / `unknown_count` / `catchall_count` | integer | Result counts; only when `finished`. |
| `credits_consumed` | float | Only when `finished`. |
| `credits_remaining` | float | Only when `finished`. `-1` means unlimited. |
| `stopped` | boolean | Only present (`true`) when the task was stopped via `POST /v1/verify/bulk/stop` or the web app. |
| `not_verified_count` | integer | Stopped tasks only, when `finished`: emails that got no result (not submitted, or given up when the task was stopped). Not charged. |

### Example

```bash
curl "https://api.bounceban.com/v1/verify/bulk/status?id=6374973d2307debafb85a58d" \
  -H "Authorization: YOUR_API_KEY"
```

Finished task:

```json
{
  "id": "6374973d2307debafb85a58d",
  "status": "finished",
  "total_count": 2,
  "deliverable_count": 2,
  "undeliverable_count": 0,
  "risky_count": 0,
  "unknown_count": 0,
  "credits_consumed": 2.0,
  "credits_remaining": 14973.0
}
```

Task being stopped (after `POST /v1/verify/bulk/stop`, until the emails still being verified finish or 60 seconds pass):

```json
{
  "id": "6374973d2307debafb85a58d",
  "status": "verifying",
  "stopped": true,
  "total_count": 39609,
  "finished_count": 1210
}
```

Stopped task:

```json
{
  "id": "6374973d2307debafb85a58d",
  "status": "finished",
  "stopped": true,
  "total_count": 1933,
  "not_verified_count": 37676,
  "deliverable_count": 1749,
  "undeliverable_count": 179,
  "risky_count": 5,
  "unknown_count": 0,
  "catchall_count": 667,
  "credits_consumed": 1933.0,
  "credits_remaining": 99104.0
}
```

---

## Get results for specific emails

```
POST https://api.bounceban.com/v1/verify/bulk/emails
Content-Type: application/json
```

### Body parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Bulk task ID. |
| `emails` | string[] | Yes | Up to **100** emails, all from this task. |

### Example

```bash
curl -X POST "https://api.bounceban.com/v1/verify/bulk/emails" \
  -H "Authorization: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "6374973d2307debafb85a58d", "emails": ["dev@bounceban.com"]}'
```

```json
{
  "result": "ok",
  "items": [
    {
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
      "verify_at": "2022-11-16T07:54:37.480Z"
    }
  ]
}
```

`result` is `ok` on success, or `error` (with a `msg`) if the task has not started verifying yet (still importing or queued).

For a stopped task, emails that got no result are returned with `"status": "canceled"` (not verified, not charged).

---

## Dump all results as JSON (paginated)

```
GET https://api.bounceban.com/v1/verify/bulk/dump?id=TASK_ID
```

Works even while the task is still running (omit `state` to get everything verified so far). Results available for 90 days.

### Parameters (query)

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Bulk task ID. |
| `state` | string | No | Filter: `deliverable`, `risky`, `undeliverable`, `unknown`. Omit to get all verified emails, including in-progress tasks. |
| `cursor` | string | No | Pagination cursor from the previous response. |
| `page_size` | integer | No | 100-3000, default 100. |
| `retrieve_all` | string | No | Set `1` to fetch everything at once (only if the task has <= 20,000 emails; ignores `cursor` and `page_size`). |

### Pagination loop for agents

1. Request without `cursor`.
2. Read `items` and `cursor` from the response.
3. If `cursor` is non-null, request again with `cursor=<value>`.
4. Stop when `cursor` is null.

`result` is `ok` on success, or `error` (with a `msg`) if the task has not started verifying yet, if `state` is set and the task has not finished yet, or if the `cursor` is no longer valid for this task (start again without a `cursor`).

### Example

```bash
curl "https://api.bounceban.com/v1/verify/bulk/dump?id=6374973d2307debafb85a58d&page_size=100" \
  -H "Authorization: YOUR_API_KEY"
```

```json
{
  "result": "ok",
  "cursor": null,
  "items": [
    {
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
      "verify_at": "2022-11-16T07:54:37.480Z"
    }
  ]
}
```

---

## Export results to a CSV file

```
POST https://api.bounceban.com/v1/verify/bulk/export
Content-Type: application/json
```

Returns a public download link that **expires 24 hours** after it is generated. Sending the same request again returns a new link to the same file, at no charge, anytime within the 90-day retention window. Only works after the task has **finished**; otherwise `result` is `error`.

File generation may take time: ~30 s for 100k emails, ~2 min for 400k. The first request waits up to 30 seconds for the file; later requests for the same export wait about 5 seconds. **If the file is not ready, the response is still HTTP `200` with `result: ok`, but it has a `msg` and no `download_url`.** Check for `download_url` rather than `result`, wait a few seconds and send the same request again - max **15 requests per export per 15 minutes**.

In the CSV, the Verification time column is in **UTC**, formatted as `YYYY-MM-DD HH:MM:SS`.

### Body parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Completed bulk task ID. |
| `keep_all_rows` | boolean | No | `true` keeps all source CSV rows (even without email). Only for tasks created via `/v1/verify/bulk/file`. Default `false`. |
| `criteria` | object | No | Filter which emails to export (see below). |

### `criteria` fields (all optional booleans unless noted)

| Field | Default | Description |
| --- | --- | --- |
| `deliverable` | `true` | Include deliverable emails. |
| `risky` | `false` | Include risky emails. |
| `risky_score` | `50` | Integer 0-100. Minimum score for risky emails; only if `risky` is `true`. |
| `undeliverable` | `false` | Include undeliverable emails. |
| `unknown` | `false` | Include unknown emails. |
| `free` | `true` | Include free-provider emails. |
| `role` | `true` | Include role emails. |
| `accept_all` | `true` | Include accept-all emails. |
| `disposable` | `false` | Include disposable emails. |

### Example

```bash
curl -X POST "https://api.bounceban.com/v1/verify/bulk/export" \
  -H "Authorization: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "6374973d2307debafb85a58d", "criteria": {"deliverable": true, "risky": true, "risky_score": 70}}'
```

```json
{
  "result": "ok",
  "download_url": "https://bounceban.s3.us-west-2.amazonaws.com/export/bulk/9864045598016702504.csv?X-Amz-Algorithm=AWS4-HMAC-SHA256&...&X-Amz-Expires=86400&..."
}
```

File still being generated:

```json
{ "result": "ok", "msg": "The export is not ready, please try again later." }
```

Task not finished:

```json
{ "result": "error", "status": "verifying", "msg": "The bulk email verification task has not finished yet, please try again later." }
```

---

## Stop a bulk task

```
POST https://api.bounceban.com/v1/verify/bulk/stop
Content-Type: application/json
```

Stops a queued or verifying task that belongs to your account. Results already returned are kept.

- **Queued task:** stopped immediately. No email is verified and all credits charged for the task are refunded.
- **Verifying task:** emails not yet submitted are not verified. Emails already being verified get up to **60 seconds** to finish; after that they are given up, and any result that arrives later is **not** returned (no webhook, not in `dump`/`emails`/`export`). When the task finishes, credits for every email without a result are refunded.
- The task finishes (and the `url_finished` webhook is sent) as soon as all emails being verified finish, or after 60 seconds, whichever comes first.
- Calling stop again on a stopping/stopped task is safe and returns `result: ok`.

### Body parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Bulk task ID. |

### Example

```bash
curl -X POST "https://api.bounceban.com/v1/verify/bulk/stop" \
  -H "Authorization: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "6374973d2307debafb85a58d"}'
```

Verifying task (being stopped):

```json
{
  "result": "ok",
  "id": "6374973d2307debafb85a58d",
  "status": "verifying",
  "stopped": true,
  "msg": "The task is being stopped. Emails not yet submitted will not be verified, and emails still being verified will be given up to 60 seconds to finish. Credits for all unverified emails will be refunded when the task finishes."
}
```

Queued task, or a task that has already been stopped:

```json
{
  "result": "ok",
  "id": "6374973d2307debafb85a58d",
  "status": "finished",
  "stopped": true,
  "msg": "The task has been stopped. Credits for all unverified emails have been refunded."
}
```

| Field | Type | Description |
| --- | --- | --- |
| `result` | string | `ok` when the task is stopping or stopped. |
| `status` | string | `verifying` while stopping, `finished` once stopped. Poll `GET /v1/verify/bulk/status` until `finished`. |
| `stopped` | boolean | Always `true` on success. |

Returns `400` if the task is not queued or verifying (for example still importing, or already finished).

---

## Delete a bulk task

```
POST https://api.bounceban.com/v1/verify/bulk/destroy
Content-Type: application/json
```

**Irreversible.** The task and all its data are removed immediately.

### Body parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Bulk task ID. |

### Example

```bash
curl -X POST "https://api.bounceban.com/v1/verify/bulk/destroy" \
  -H "Authorization: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "6374973d2307debafb85a58d"}'
```

```json
{ "result": "ok" }
```

`result` is `error` (with a `msg`) if the task has not finished yet. Wait until it finishes, or stop it first with `POST /v1/verify/bulk/stop`.

---

## Error responses (all bulk endpoints)

| HTTP status | Meaning |
| --- | --- |
| `400` | Invalid parameter. |
| `401` | API key missing or invalid, IP address not whitelisted, or account blocked - see `msg`. A disabled or expired key also returns `401`, with `error` set to `api_key_disabled` or `api_key_expired`; an account whose email has not been verified gets `error: account_not_activated`. |
| `403` | Insufficient credits (`credits_required`, `credits_remaining` in body), or the API key reached its daily or monthly quota (`error: api_key_quota_exceeded`, plus `quota_period` and `quota_resets_at`). A task that needs more than what is left is rejected as a whole. |
| `429` | Rate limited, or the account already has the maximum number of active bulk tasks (200 by default). |
| `500` | Unexpected error. |
