---
title: "Errors and rate limits"
description: "Every error the inbound API returns, and what to do about it."
sidebar:
  badge:
    text: "Updated"
    variant: "note"
---

These are the errors of the API for programs, which use an API key. For the errors in your own UI, see [Handle errors](../build-your-ui/errors).

## Error format

Use the `code` in your program. The `detail` text is for people, and can change.

```json
{
  "status": 413,
  "title": "FileTooLarge",
  "detail": "\"scan.pdf\" is larger than the size limit for this source.",
  "instance": "/api/v1/inbound/src_…",
  "code": "FileTooLarge"
}
```

## Error codes

| HTTP | code | Cause | What to do |
|---|---|---|---|
| 400 | `FileMissing` | No file, more than 20 files, or not multipart/form-data. | Send 1–20 files in form fields named `file`. |
| 400 | `InvalidField` | Idempotency-Key over 100 or externalReference over 200 characters. | Shorten the value. |
| 401 | `ApiKeyMissing` | No `X-Api-Key` header. | Add the header. |
| 401 | `ApiKeyInvalid` | Wrong, revoked or expired key, or a key for another source. | Check the key and the endpoint. |
| 401 | `SignatureMissing` | Signing is required but a header is missing. | Send `X-Timestamp` and `X-Signature`. |
| 401 | `SignatureExpired` | Timestamp more than 300 seconds from the server clock. | Synchronise your clock; sign just before sending. |
| 401 | `SignatureInvalid` | The signature does not match. | Sign the exact bytes sent, with the full secret, as lowercase hex. |
| 403 | `IpNotAllowed` | Caller address not in the allowed list. | Ask the administrator to add your address. |
| 403 | `SourceDisabled` | The source is disabled. | Ask the administrator to enable it. |
| 403 | `QuotaExceeded` | The monthly page limit is reached. | Wait for next month or ask for a higher limit. |
| 404 | `DocumentNotFound` | No such document for this source. | Check the document ID and source. |
| 409 | `IdempotencyConflict` | The key was already used with different files. | Use a new Idempotency-Key. |
| 413 | `FileTooLarge` | A file is over the source's size limit. | Send a smaller file. |
| 415 | `UnsupportedFileType` | A file is not PDF, JPG or PNG. | Convert the file. |
| 422 | `FileUnreadable` | A file is empty, damaged or password-protected. | Send a readable, unprotected file. |
| 422 | `PageLimitExceeded` | A document has more pages than allowed. | Split the document. |
| 429 | `RateLimited` | Too many requests, or blocked after failed authentications. | Wait for `Retry-After` seconds. |
| 503 | `ServiceUnavailable` | The document could not be stored. | Retry later with the same Idempotency-Key. |

## Which requests to send again

| Error | What to do |
|---|---|
| `429` | Wait for the seconds in `Retry-After`, then send again |
| `503` | Wait a short time, then send again. Wait longer after each failure |
| Other `4xx` | Correct the request first. The same request fails again |

- Use the same `Idempotency-Key` each time, so that nothing is imported twice.
- After 20 requests with a wrong key or signature in 5 minutes, the server blocks you for 15 minutes. Correct it before you try again.

An administrator sees refused requests in the **Requests** list of the API source and in the audit log.
