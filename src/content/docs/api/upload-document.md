---
title: "Upload a document"
description: "Send one document, get its ID at once, and read the results when processing is done."
---

## Before you start

- You have the endpoint and the API key of an API source. See [Before you start](./overview#before-you-start).
- The key is saved in the variable `BOLDIDP_API_KEY`, which the examples read. See [Save the key on your computer](./authentication#save-the-key-on-your-computer).
- You have a PDF, JPG or PNG file.

## Step 1: Send the file

```bash
curl -X POST "https://idp.example.com/api/v1/inbound/src_XXXXXXXXXXXXXXXXXXXXXXXX" \
  -H "X-Api-Key: $BOLDIDP_API_KEY" \
  -H "Idempotency-Key: INV-1001" \
  -F "file=@invoice.pdf" \
  -F "externalReference=INV-1001"
```

`Idempotency-Key` and `externalReference` are optional. The request looks like this:

```
POST /api/v1/inbound/{sourceId}
Content-Type: multipart/form-data
X-Api-Key: bdi_…
Idempotency-Key: INV-1001            (optional)
X-Timestamp / X-Signature            (when signing is required)

file=@invoice.pdf
externalReference=INV-1001          (optional)
```

For signed requests, and for examples in C#, Node.js and Python, see [API source endpoints](./api-source-endpoints).

The answer is `202 Accepted`. Save the `documentId`:

```json
{
  "documentId": "3f2a…",
  "status": "Queued",
  "externalReference": "INV-1001",
  "receivedAt": "2026-12-17T10:15:30Z",
  "statusUrl": "/api/v1/inbound/src_…/documents/3f2a…"
}
```

## Step 2: Get the status and the values

Ask again every few seconds until the status is `Completed`, `Failed` or `Rejected`.

```bash
curl "https://idp.example.com/api/v1/inbound/src_XXXXXXXXXXXXXXXXXXXXXXXX/documents/{documentId}" \
  -H "X-Api-Key: $BOLDIDP_API_KEY"
```

```json
{
  "documentId": "3f2a…",
  "status": "Completed",
  "stage": "…",
  "externalReference": "INV-1001",
  "receivedAt": "2026-12-17T10:15:30Z",
  "completedAt": "2026-12-17T10:16:05Z",
  "fields": [
    {
      "fieldId": "…",
      "fieldName": "InvoiceNumber",
      "fieldValue": "INV-1001",
      "confidence": 90,
      "pageNumber": 1,
      "boundingBox": { "page": 1, "x": 188.25, "y": 230.25, "width": 91.5, "height": 17.25 },
      "needsReview": false
    }
  ],
  "failure": null
}
```

`fields` has one item for each value.

| status | Meaning |
|---|---|
| `Queued` | Received. It waits to start |
| `Processing` | The server is reading the document |
| `InReview` | A person must check it, or is checking it now |
| `Completed` | Approved. Use the values in `fields` |
| `Failed` | The server could not process it. `failure.code` is `ProcessingFailed` |
| `Rejected` | A person rejected it. `failure.code` is `RejectedInReview` |

**Tip:** Do you want Bold IDP to send the values to you instead? Ask your administrator for a REST API [destination](../user-guide/integrations/destinations).

## Send again safely

If the connection breaks, you may not know whether the file arrived. With an `Idempotency-Key`, you can send it again without creating a second document:

- **Same key, same files, within 7 days:** you get the first answer again, with the header `Idempotent-Replay: true`.
- **Same key, other files:** you get `409 IdempotencyConflict`.
- **After `503 ServiceUnavailable`:** send again with the same key.

## If something goes wrong

| You see | Cause and fix |
|---|---|
| `400 FileMissing` | The form field must be named `file` |
| `401` | See [Authentication](./authentication#if-something-goes-wrong) |
| `415 UnsupportedFileType` | The file is not a PDF, JPG or PNG |

[Errors and rate limits](./errors) has all codes.

## Next steps

- [Batch uploads](./batch-uploads): send several files at once.
- [API source endpoints](./api-source-endpoints): copy complete examples in four languages.
