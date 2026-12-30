---
title: "Upload and track documents"
description: "Add upload, a document list, status updates and downloads to your UI."
sidebar:
  badge:
    text: "New"
    variant: "success"
---

You will add the document part of your UI: upload files, show them in a list, follow their status, and download the data.

## Before you start

- People can sign in to your UI. The examples use `api` and `request` from `api.js` in [Sign-in and permissions](./sign-in#step-1-create-a-helper-for-all-requests).
- The user has the `Documents.Upload` permission. The roles Tenant Administrator and Document Processor have it.

**Note:** This page is for people who upload in a browser. For a program that sends documents without a person, see [Upload a document](../api/upload-document). It uses another address and an API key.

## Step 1: Upload files

Add a file field to your page:

```html
<input id="files" type="file" accept=".pdf,.png,.jpg,.jpeg" multiple>
```

Send each file in its own request:

```js
import { api, request } from './api.js';

export async function upload(file) {
  const form = new FormData();
  form.append('document', file); // the field must be named "document"
  const { documentId } = await api('POST', '/documents/upload', form);
  return documentId;
}

// Example: upload everything the user chose, and collect the errors.
export async function uploadAll(files) {
  const errors = [];
  for (const file of files) {
    try {
      await upload(file);
    } catch (error) {
      errors.push(`${file.name}: ${error.message}`);
    }
  }
  return errors;
}
```

| Rule | Value |
|---|---|
| File types | PDF, PNG, JPG and JPEG |
| Largest file | 50 MB |
| Files per request | 1 |

The server answers at once and reads the document in the background.

**Important:** A successful upload does not mean that the file can be read. A damaged file is accepted first and gets the status `Failed` a moment later.

## Step 2: Show the document list

```js
export async function listDocuments({ page = 1, status = '', search = '' } = {}) {
  const pageSize = 20;
  const query = new URLSearchParams({ page, pageSize, status, search });
  const response = await request('GET', `/documents?${query}`);
  const { data } = await response.json();
  const total = Number(response.headers.get('X-Total-Count'));
  return { documents: data, total, pages: Math.ceil(total / pageSize) };
}
```

The newest document comes first. Each item has these fields, and some more:

```json
{
  "documentId": "dd766447-71e4-4c98-9686-ceb730f6fbd4",
  "displayFileName": "invoice.pdf",
  "documentType": "Invoice",
  "documentStatus": "ReviewRequired",
  "extractionConfidence": 96,
  "uploadedAtUtc": "2026-12-30T08:08:37.8524354+00:00",
  "failureReason": null
}
```

You can filter the list. An empty filter is ignored.

| Filter | Example | Finds |
|---|---|---|
| `status` | `ReviewRequired` | Documents with this status |
| `search` | `invoice` | Part of the file name, and other details |
| `schema` | `Invoice` | Part of the schema name |
| `from`, `to` | `2026-12-01` | Uploaded in this period |
| `page`, `pageSize` | `1`, `20` | One page. At most 200 per page |

**Page numbers:** the header `X-Total-Count` holds the number of all documents that match the filters, on all pages. The code uses it to calculate `pages`. Show **Next** while `page` is smaller than `pages`.

**Important:** Always send both `page` and `pageSize`. Without them, the server returns every document.

## Step 3: Show the status

Show `documentStatus` in words that your users understand:

| `documentStatus` | Suggested text | What the user can do |
|---|---|---|
| `Uploaded` | Waiting | Wait |
| `Processing` | Reading | Wait |
| `ReviewRequired` | Needs review | Open the review |
| `Ready` | Finishing | Wait |
| `Completed` | Approved | Use the data |
| `Rejected` | Rejected | Upload the file again, or delete it. It cannot be processed again |
| `Failed` | Could not be read | Read `failureReason`, then upload a better file |
| `Archived` | Archived | Look only |

Other parts of the API use other names for the same thing. `ReviewRequired` is `NeedsReview` in the reviews API and in `businessStatus`, and `InReview` in the API for programs.

## Step 4: Update the status by itself

The server does not send messages to the browser. Ask for the status every few seconds, and stop when nothing is being read any more.

For one document:

```js
const WORKING = ['Uploaded', 'Processing', 'Ready'];

export async function waitForDocument(documentId, onChange) {
  while (true) {
    const { status, progress } = await api('GET', `/documents/${documentId}/status`);
    onChange(status, progress); // progress goes from 0 to 100
    if (!WORKING.includes(status)) return status;
    await new Promise((resolve) => setTimeout(resolve, 2000));
  }
}
```

For a list, load the list again instead of asking for each document:

```js
export async function watchList(show) {
  while (true) {
    const { documents } = await listDocuments();
    show(documents);
    if (!documents.some((item) => WORKING.includes(item.documentStatus))) return;
    await new Promise((resolve) => setTimeout(resolve, 5000));
  }
}
```

Call `watchList` again after each upload.

## Step 5: Show the extracted fields

```js
export const getFields = (documentId) => api('GET', `/documents/${documentId}/fields`);
```

```json
[
  {
    "fieldId": "4b19d7ff-a26c-4ec2-ac8e-e63a2a77655a",
    "fieldName": "InvoiceNumber",
    "fieldValue": "INV-1001",
    "confidence": 95,
    "pageNumber": 1,
    "boundingBox": { "page": 1, "x": 165.8, "y": 107.5, "width": 59.1, "height": 14 },
    "needsReview": false
  }
]
```

`confidence` goes from 0 to 100. The list contains only fields that have a value. When a person corrected a value, you get the corrected one. To let a person correct values, [build the review screen](./review-screen).

## Step 6: Download the data

A normal link does not work here, because it cannot send the token. Get the file with your helper and save it:

```js
export async function download(documentId, format, fileName) {
  const response = await request('GET', `/documents/${documentId}/export/${format}`);
  const address = URL.createObjectURL(await response.blob());
  const link = document.createElement('a');
  link.href = address;
  link.download = `${fileName}.${format}`;
  link.click();
  URL.revokeObjectURL(address);
}
```

`format` is `json`, `csv`, `xml` or `xlsx`. For the original file, use `/documents/{documentId}/file?download=true` in the same way.

The JSON file contains every field of the schema. A field without a value is `null`.

**Important:** The data can be downloaded before anyone approved it. Offer the download only when the status is `Completed`.

## Step 7: Process again or delete

| Task | Request | Permission |
|---|---|---|
| Process a document again | `POST /api/v1/documents/{documentId}/reprocess` | `Documents.Classify` |
| Delete documents, up to 500 | `POST /api/v1/documents/delete` with `{ "documentIds": ["…"] }` | `Documents.Upload` |

Both answers list what was done and what was skipped, with the reason:

```json
{
  "deleted": ["43a5a2c8-84b5-496b-82f7-e4d95ea68f8b"],
  "skipped": [],
  "filesNotRemoved": []
}
```

Process a document again after you changed a schema, or when reading failed for a passing reason. A file that is damaged or empty must be uploaded again.

**Caution:** Deleting is permanent. Ask the user to confirm it.

### Process many documents again

After you add or change a schema, you often want to process all waiting documents again. The user needs `Documents.Classify`:

```js
export const countForReprocess = async (scope) =>
  (await api('GET', `/documents/reprocess/candidates?scope=${scope}`)).count;

// target is { scope: 'notApproved' } or { documentIds: ['…'] }, up to 500 documents.
export const reprocessMany = (target, readAgain = false) =>
  api('POST', '/documents/reprocess', { ...target, reextract: readAgain });
```

| `scope` | Which documents |
|---|---|
| `notApproved` | All that are not approved yet |
| `failed` | Those with the status `Failed` |
| `unclassified` | Those for which no schema was found |

- **Ask first.** Call `countForReprocess` and show the number, for example "Process 12 documents again?"
- **`readAgain`:** With `false`, the server uses the text that it already has. This is faster and enough after a schema change. With `true`, it reads the files again.
- **The answer** has `queued` with the document IDs, and `skipped` with a `reason` for each document. Approved and rejected documents are always skipped, and so are documents that another person is reviewing. The number from `countForReprocess` still includes the ones in review, so show how many were skipped.

**Caution:** A waiting review is replaced by a new one. Corrections that were saved as a draft are lost. If the user who sends the request is reviewing one of the documents, their own corrections are lost too.

## Step 8: Send an older document to a new destination

You need this step only if you use [destinations](./destinations). New approvals are sent to your destinations by themselves. A document that was approved before you added a destination is not. Send it with this request:

```http
POST /api/v1/documents/{documentId}/export
```

```json
{ "exportId": "1fd88a60-7af9-47c1-a9e1-3e5e7798859e", "status": "Pending" }
```

The user needs the `Review.Manage` permission, which only the Tenant Administrator role has. A destination that already has the document does not get it again. The answer is `409` when the document is not approved, or when there is nothing new to send.

## Step 9: Show what happened to a document

The history lists every step of a document, newest first: uploaded, read, reviewed and approved.

```js
export const getHistory = (documentId) => api('GET', `/documents/${documentId}/history`);
```

```json
[
  {
    "eventType": "AutoApproved",
    "description": "Auto Approved",
    "category": "Workflow",
    "user": "system",
    "timestamp": "2026-12-30T10:29:20.5569373Z",
    "fieldChanges": []
  }
]
```

- **`description`** is the text for your users.
- **`category`** is `System`, `Workflow`, `Review`, `UserAction` or `Error`. To get only one, add it to the address: `/history?category=Error`.
- **`user`** is `system` when no person did it. Otherwise, it is the ID of the user, or for some events the name. Only a Tenant Administrator can look up the name for an ID, with `GET /admin/users`. For other people, show "A user" instead of an ID.
- **`fieldChanges`** lists corrected values, with `before` and `after`.

**Check:** Open the history of a new invoice. The oldest event is **Document Uploaded**.

## If something goes wrong

| You see | Cause and fix |
|---|---|
| `400`, **The Document field is required** | The form field has another name. It must be `document` |
| `400`, **Only PDF, PNG and JPEG files are supported** | Another file type, or the browser sent an unknown type for the file |
| `403` on upload | The user does not have `Documents.Upload` |
| `413` | The file is larger than 50 MB, or your web server has a lower limit. See [Connect your UI](./connect-your-ui#if-something-goes-wrong) |
| `409`, **Another person is reviewing this document** | Process it again when that person is finished |
| `409`, **The type can only be changed while the document is in review** | See [Correct the document type](./review-screen#correct-the-document-type) |
| Status `Failed` | Show `failureReason`, for example **Invalid or Corrupted Document** |
| An approved document shows `NotExported` | No destination was set up when it was approved. This is normal if you read the data through the API. To send it later, see [Step 8](#step-8-send-an-older-document-to-a-new-destination) |

## Next steps

- [Show the document and highlight fields](./show-document)
- [Build the review screen](./review-screen): let people check and approve values.
- [Handle errors](./errors)
