---
title: "Upload policy and limits"
description: "Which files the API accepts, how large they can be, and how many you can send."
---

These rules are for programs that send documents with an API key. An administrator can change some of them, so your server may have other values.

## Files

| Rule | Value |
|---|---|
| File types | PDF, JPG/JPEG and PNG. The server checks the content, not only the file name |
| File size | 1 to 100 MB. Each API source has its own limit |
| Files in one request | 1 to 20, each in a form field named `file` |
| Pages in one document | 500. An administrator can allow up to 2,000 |
| Size of the whole request | About 101 MB |
| Not accepted | Empty, damaged and password-protected files |

## Fields

Both are optional.

| Name | Where | Rule |
|---|---|---|
| `externalReference` | Form field | Your own ID, up to 200 characters. You get it back in every answer |
| `Idempotency-Key` | Header | Up to 100 characters. The server remembers it for 7 days. See [Send again safely](./upload-document#send-again-safely) |

## Rate limits

| Limit | Default |
|---|---|
| Requests for one source | 60 in a minute, and 10,000 in a day |
| Requests for all sources together | 300 in a minute |
| Failed attempts with a wrong key or signature | 20 in 5 minutes. The caller is then blocked for 15 minutes |
| Pages in a month | No limit, unless an administrator sets one |

At a limit, you get `429`. The `Retry-After` header says how many seconds to wait. The monthly page limit gives `403 QuotaExceeded` instead.

## Next steps

- [Errors and rate limits](./errors): what to do for each error.
