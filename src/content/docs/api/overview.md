---
title: "Send documents from a program"
description: "Send documents to Bold IDP from your own applications, and follow their processing."
sidebar:
  label: "Overview"
  badge:
    text: "Updated"
    variant: "note"
---

## What the API does

Your application sends a document over HTTPS. Bold IDP replies at once with a document ID and a status URL, processes the document in the background, and your application reads the status and extracted fields when it is done.

| Step | Request |
|---|---|
| 1. Send a document | `POST /api/v1/inbound/{sourceId}` with the file as `multipart/form-data` |
| 2. Get its status and data | `GET /api/v1/inbound/{sourceId}/documents/{documentId}` |

![Get an API source from your administrator, post the file, save the document ID and status URL, poll the status, then read the extracted fields. On an error, check the error code.](../../../assets/flow-api-upload.svg)

## Before you start

An administrator creates an **API source** for your application in **Integrations › REST API** and gives you:

- the **endpoint**, for example `https://idp.example.com/api/v1/inbound/src_XXXXXXXXXXXXXXXXXXXXXXXX`;
- the **API key** (starts with `bdi_`);
- the **HMAC secret** (starts with `bdi_hs_`), if request signing is required.

See [API sources](../user-guide/integrations/api-sources) for the screens.

**No web app?** You can create the API source with requests instead. See [Set up an API source through the API](./api-source-setup).

**Note:** These pages are for programs that send documents without a person. To build screens for people, see [Build your own UI](../build-your-ui/overview).

## Conventions

- All requests use HTTPS. Responses are JSON; errors use `application/problem+json` with a stable `code`.
- Times are ISO 8601 in UTC.
- Keep credentials in environment variables or a vault, never in source code.

## Guide contents

| Page | Covers |
|---|---|
| [Authentication](./authentication) | API key, HMAC signing, and the planned client ID and secret flow |
| [Upload policy and limits](./upload-policy) | File types, sizes, pages and rate limits |
| [Upload a document](./upload-document) | The request, response, idempotency and status polling |
| [Batch uploads](./batch-uploads) | Several files in one request |
| [API source endpoints](./api-source-endpoints) | Full reference with examples in four languages |
| [Rotate and revoke credentials](./rotate-revoke) | Changing keys without downtime |
| [Errors and rate limits](./errors) | Every error code and what to do |
