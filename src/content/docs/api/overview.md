---
title: "Send documents from a program"
description: "Send documents to Bold IDP from your own applications, and follow their processing."
sidebar:
  label: "Overview"
  badge:
    text: "Updated"
    variant: "note"
---

Your program sends a document. Bold IDP answers at once with a document ID, and reads the document in the background. When it is done, your program gets the values.

## How it works

| Step | Request |
|---|---|
| 1. Send a document | `POST /api/v1/inbound/{sourceId}` with the file as `multipart/form-data` |
| 2. Get its status and data | `GET /api/v1/inbound/{sourceId}/documents/{documentId}` |

![Get an API source from your administrator, post the file, save the document ID and status URL, poll the status, then read the extracted fields. On an error, check the error code.](../../../assets/flow-api-upload.svg)

## Before you start

You need an **API source**. An administrator creates it in **Integrations › REST API** and gives you:

- the **endpoint**, for example `https://idp.example.com/api/v1/inbound/src_XXXXXXXXXXXXXXXXXXXXXXXX`;
- the **API key** (starts with `bdi_`);
- the **HMAC secret** (starts with `bdi_hs_`), if request signing is required.

See [API sources](../user-guide/integrations/api-sources) for the screens.

**No web app?** You can create the API source with requests instead. See [Set up an API source through the API](./api-source-setup).

**Note:** These pages are for programs that send documents without a person. To build screens for people, see [Build your own UI](../build-your-ui/overview).

## Good to know

- Send all requests over HTTPS. The answers are JSON.
- When a request fails, use the `code` in the answer. It stays the same between versions.
- Times are in UTC, in the ISO 8601 format.
- Keep keys in environment variables or a vault, never in source code.

## Next steps

1. [Authentication](./authentication): send the API key, and sign requests if needed.
2. [Upload a document](./upload-document): send a file and read its values.
3. [Batch uploads](./batch-uploads): send several files at once.
4. [API source endpoints](./api-source-endpoints): copy complete examples in four languages.
5. [Upload policy and limits](./upload-policy): see which files are accepted, and how many.
6. [Errors and rate limits](./errors): find every error code and what to do.
7. [Rotate and revoke credentials](./rotate-revoke): change a key without stopping uploads.
