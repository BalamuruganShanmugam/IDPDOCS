---
title: "Batch uploads"
description: "Send up to 20 files in one request."
---

You can send up to 20 files in one request. Each file becomes its own document.

## Send the files

Repeat the `file` form field for each file. `externalReference` and `Idempotency-Key` are optional, and are for the whole request. The example reads the API key from the variable `BOLDIDP_API_KEY`. See [Save the key on your computer](./authentication#save-the-key-on-your-computer).

```bash
curl -X POST "https://idp.example.com/api/v1/inbound/src_XXXXXXXXXXXXXXXXXXXXXXXX" \
  -H "X-Api-Key: $BOLDIDP_API_KEY" \
  -H "Idempotency-Key: BATCH-2026-12-17-01" \
  -F "file=@invoice1.pdf" \
  -F "file=@invoice2.pdf" \
  -F "externalReference=BATCH-2026-12-17-01"
```

## Read the answer

The answer is `202 Accepted`, with one item for each file:

```json
{
  "status": "Queued",
  "externalReference": "BATCH-2026-12-17-01",
  "receivedAt": "2026-12-17T10:15:30Z",
  "items": [
    { "documentId": "…", "status": "Queued", "originalFileName": "invoice1.pdf", "statusUrl": "…" },
    { "documentId": "…", "status": "Queued", "originalFileName": "invoice2.pdf", "statusUrl": "…" }
  ]
}
```

## All or nothing

The server checks all files before it saves any. If one file is not accepted, it refuses the whole request, and creates no document. The error says which rule failed. Correct or remove that file, then send the request again.

**Note:** ZIP files are not accepted.

To get the status and values of each document, see [Upload a document](./upload-document#step-2-get-the-status-and-the-values).
