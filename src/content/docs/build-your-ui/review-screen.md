---
title: "Build the review screen"
description: "Let people check a document, correct its values, and approve or reject it in your UI."
sidebar:
  badge:
    text: "New"
    variant: "success"
---

You will build the screen where a person checks a document that the server was not sure about. The person sees the document and its values side by side, corrects them, and approves or rejects the document.

## Before you start

- The user has the `Review.Read` and `Review.Work` permissions. See [Sign-in and permissions](./sign-in#step-4-show-only-what-the-user-may-use).
- You have `api.js` from [Sign-in and permissions](./sign-in#step-1-create-a-helper-for-all-requests) and `viewer.js` from [Show the document and highlight fields](./show-document).
- A document waits for review. Upload `invoice-missing-values.pdf` from the [sample app](./quick-start) to get one.

This page explains how the screen works. For every request and field, see [Review documents through the API](../api/review-api).

## How a review works

1. Your UI **locks** the review, so that two people do not change it at the same time.
2. While the person works, your UI tells the server every 30 seconds that they are still there.
3. The person corrects the values, and saves a draft if they want to stop and continue later.
4. The person approves or rejects. The lock ends by itself.

Two values protect the review. Your UI must keep them:

| Value | Purpose |
|---|---|
| `sessionId` and `lockGeneration` | Prove that this browser tab holds the lock |
| `rowVersion` | The version of the review. It changes after a lock and after each saved draft. Always send the newest one |

## Step 1: Show the waiting reviews

Put the code of Steps 1 to 5 in a file named `review.js`:

```js
import { api, getToken } from './api.js';

export async function listReviews(page = 1) {
  const answer = await api('GET', `/reviews?status=NeedsReview&page=${page}&pageSize=20`);
  return { reviews: answer.items, total: answer.totalCount };
}
```

Show `documentName`, `documentType` and `issueCount` in your list. Open a review with its `reviewId`.

## Step 2: Open and lock a review

Lock first, then read the fields. This way you always show the newest values.

```js
let review = null; // the review that is open now

export async function openReview(reviewId, onLockLost) {
  let lock = null;
  let lockedBy = null;
  try {
    lock = await api('POST', `/reviews/${reviewId}/lock`, { newSession: true });
  } catch (error) {
    if (error.status !== 423) throw error;
    lockedBy = error.details.lockedByName; // someone else is working on it
  }

  const workspace = await api('GET', `/reviews/${reviewId}/workspace`);
  if (lock) {
    review = { id: reviewId, lock, rowVersion: lock.rowVersion, fields: workspace.fields };
    keepLock(onLockLost);
  }
  return { workspace, lockedBy };
}
```

When `lockedBy` has a name, show the values without letting the person change them, for example with the text "Priya Raman is working on this review."

**Note:** The same person gets this answer too when the review is open in another tab.

## Step 3: Keep the lock

The lock ends after 90 seconds unless your UI renews it. The reply to the lock request says how often to do this, in `heartbeatSeconds`.

```js
let timer = null;
let userActive = true;
for (const name of ['keydown', 'pointerdown', 'scroll']) {
  window.addEventListener(name, () => { userActive = true; }, { capture: true, passive: true });
}

function keepLock(onLockLost) {
  clearInterval(timer);
  timer = setInterval(async () => {
    const { sessionId, lockGeneration } = review.lock;
    const wasActive = userActive;
    userActive = false;
    try {
      await api('POST', `/reviews/${review.id}/lock/heartbeat`, { sessionId, lockGeneration, userActive: wasActive });
    } catch (error) {
      if (error.status !== 423) return; // for example no network: try again next time
      forgetReview();
      onLockLost();
    }
  }, review.lock.heartbeatSeconds * 1000);
}

function forgetReview() {
  clearInterval(timer);
  review = null;
}
```

Send `userActive: true` only when the person really did something. After 20 minutes without activity, the server gives the review free for others.

## Step 4: Save, approve and reject

```js
// The values to send. "values" maps a fieldId to the text in its input box.
function collect(values) {
  return review.fields
    .map((field) => ({ field, value: (values[field.fieldId] || '').trim() }))
    .filter(({ field, value }) => value || field.fieldValue)
    .map(({ field, value }) => ({
      fieldId: field.fieldId,
      fieldValue: value,
      action: value === (field.fieldValue || '') ? 'Validate' : 'Correct',
    }));
}

const proof = () => ({
  rowVersion: review.rowVersion,
  sessionId: review.lock.sessionId,
  lockGeneration: review.lock.lockGeneration,
});

export async function saveDraft(values) {
  const modifiedFields = collect(values).filter((change) => change.action === 'Correct');
  const answer = await api('POST', `/reviews/${review.id}/draft`, { modifiedFields, ...proof() });
  review.rowVersion = answer.rowVersion; // needed for the next request
  for (const change of modifiedFields) {
    review.fields.find((field) => field.fieldId === change.fieldId).fieldValue = change.fieldValue;
  }
}

export async function approve(values) {
  const answer = await api('POST', `/reviews/${review.id}/approve`, { modifiedFields: collect(values), ...proof() });
  forgetReview();
  return answer.documentStatus; // "Completed"
}

export async function reject(reason) {
  const answer = await api('POST', `/reviews/${review.id}/reject`, { reason, notes: '', ...proof() });
  forgetReview();
  return answer.documentStatus; // "Rejected"
}
```

| `action` | Meaning |
|---|---|
| `Validate` | The person looked at the value and it is right |
| `Correct` | The person changed the value |

A number field must hold a number, and a date field a date. Otherwise, the server refuses the draft and the approval with `422` and a message such as `Invoice Date must be a date. "x" is not a date.`

## Step 5: Release the lock

When the person leaves without a decision, give the review free, so that others do not have to wait:

```js
export async function closeReview() {
  if (!review) return;
  const { id, lock } = review;
  forgetReview();
  await api('POST', `/reviews/${id}/unlock`, { sessionId: lock.sessionId, reason: 'exit' }).catch(() => {});
}

// The person closes the tab or reloads the page.
window.addEventListener('pagehide', () => {
  if (!review) return;
  fetch(`/api/v1/reviews/${review.id}/unlock`, {
    method: 'POST',
    keepalive: true, // lets the request finish after the page is gone
    headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${getToken()}` },
    body: JSON.stringify({ sessionId: review.lock.sessionId, reason: 'pageClose' }),
  });
});
```

If this request does not arrive, the lock ends by itself after 90 seconds.

## Step 6: Build the screen

```html
<p id="message"></p>
<div style="display: flex; gap: 24px">
  <div id="document" style="flex: 2"></div>
  <form id="review" style="flex: 1">
    <div id="values"></div>
    <button id="approve">Approve</button>
    <button id="draft" type="button">Save draft</button>
    <button id="reject" type="button">Reject</button>
    <button id="close" type="button">Close</button>
  </form>
</div>
```

```js
import { showDocument, markField, fromReview } from './viewer.js';
import * as reviews from './review.js';

const $ = (id) => document.getElementById(id);
const say = (text) => { $('message').textContent = text; };
const setEditable = (yes) => {
  document.querySelectorAll('#values input').forEach((input) => { input.readOnly = !yes; });
  for (const id of ['approve', 'draft', 'reject']) $(id).disabled = !yes;
};
const values = () => Object.fromEntries(
  [...document.querySelectorAll('#values input')].map((input) => [input.dataset.id, input.value]),
);

export async function startReview(reviewId) {
  const { workspace, lockedBy } = await reviews.openReview(reviewId, () => {
    setEditable(false);
    say('You were away for too long, or the review was released. Open it again to continue.');
  });

  await showDocument(workspace.review.documentId, $('document'));

  $('values').replaceChildren(...workspace.fields.map((field) => {
    const label = document.createElement('label');
    const input = document.createElement('input');
    input.dataset.id = field.fieldId;
    input.dataset.name = field.fieldName;
    input.value = field.fieldValue || '';
    input.onfocus = () => {
      const page = document.querySelector(`.page[data-number="${field.pageNumber || 1}"]`);
      markField($('document'), fromReview(field, workspace.viewer, page));
    };
    label.append(field.fieldName + (field.required ? ' *' : ''), input);
    return label;
  }));

  setEditable(!lockedBy);
  say(lockedBy ? `${lockedBy} is working on this review.` : 'Check the values, then approve.');
}

// Runs an action and shows what went wrong.
async function run(action, done) {
  try {
    await action();
    say(done);
    return true;
  } catch (error) {
    const { errors, ruleIssues } = error.details || {};
    const problems = [...(errors || []), ...(ruleIssues || [])]
      .map((item) => `${item.field || item.fieldName}: ${item.message}`);
    say([error.message, ...problems].join(' '));
    return false;
  }
}

$('review').onsubmit = async (event) => {
  event.preventDefault();
  if (await run(() => reviews.approve(values()), 'Approved.')) setEditable(false);
};
$('draft').onclick = () => run(() => reviews.saveDraft(values()), 'Draft saved.');
$('reject').onclick = async () => {
  const reason = prompt('Why do you reject this document?');
  if (reason && await run(() => reviews.reject(reason), 'Rejected.')) setEditable(false);
};
$('close').onclick = async () => {
  await reviews.closeReview();
  setEditable(false);
  say('Closed. The review is free for others.');
};
```

**Check:**

1. Open the review of `invoice-missing-values.pdf` and click **Approve**. You see that **InvoiceDate** and **VendorName** have no value.
2. Click into **InvoiceNumber**. Its place is marked in the document.
3. Enter `2026-12-01` and `Contoso Ltd`, then click **Approve**. You see **Approved.**
4. Open another review in two browser tabs. The second tab shows who is working on it.

## Choose the schema when several fit

Sometimes two or more schemas fit a document almost equally well. Then `workspace.schemaChoice` has a value. Otherwise, it is `null`.

```json
{
  "mustPick": true,
  "candidates": [
    { "schemaName": "Invoices EU", "documentType": "Invoice", "score": 77.5, "current": true },
    { "schemaName": "Invoices US", "documentType": "Invoice", "score": 77.5, "current": false }
  ]
}
```

**Important:** When `mustPick` is `true`, the server refuses the approval until the person chose a schema. Show the `candidates` in a list, and turn off **Approve** until then.

Add this to `review.js`:

```js
// Returns true when the server reads the document again with the new schema.
export async function chooseSchema(schemaName) {
  const answer = await api('POST', `/reviews/${review.id}/schema`, { schemaName, ...proof() });
  if (answer.reprocessing) forgetReview(); // this review was replaced by a new one
  else await closeReview();
  return answer.reprocessing;
}
```

Afterwards, go back to the list of reviews. The document is in the list again, after a few seconds when the schema changed. The person opens it and continues. Values that were not saved are lost, so ask for the schema first.

## Correct the document type

A person may see that the type is wrong, for example a purchase order that was read as an invoice. This needs the `Documents.Classify` permission. The roles Tenant Administrator, Processing Supervisor and Document Processor have it. Add this to `review.js`:

```js
export async function changeType(documentId, documentType, reason) {
  await api('POST', `/documents/${documentId}/classification/override`, { documentType, reason });
  forgetReview(); // the server replaces the review with a new one
}
```

- **`documentType`** is the document type of an active schema, for example `Purchase Order`. It is not the name of the schema. A Tenant Administrator can get the types from `GET /schema-packages`. The other two roles may not read schemas, so keep a list of your types in your UI.
- **What happens:** The server matches the text to the other schema and opens a new review. Go back to the list of reviews. The new review has another `reviewId`.
- **The document is never approved automatically** after this. A person must check it.

**Note:** While someone else holds the lock, the server refuses the change with `423`. The name of that person is in `error.details.lockedByName`. The person who holds the lock can change the type, but loses the values that were not saved. Ask them to confirm it.

**Check:** Open the review of `invoice-missing-values.pdf` and call `changeType(documentId, 'Purchase Order', 'Wrong type')`. A few seconds later, the list shows the document with the type **Purchase Order**.

## Handle errors

The helper gives you `error.status` and `error.details`:

| Status | Meaning | What your UI should do |
|---|---|---|
| `409` | The review changed since you read it, it was already decided, or you do not hold the lock | Tell the person, then open the review again. Keep the values they typed, so they are not lost |
| `422` | A required value is missing, a value has the wrong type, or a rule of the schema fails | Show the messages next to their fields. Missing and wrong values are in `error.details.errors`, failed rules in `error.details.ruleIssues` |
| `423` | Someone else holds the lock, or your lock ended | Show the values without letting the person change them |
| `403` | The user does not have `Review.Work` | Do not show the buttons |

## If something goes wrong

| You see | Cause and fix |
|---|---|
| `409` on every approve | `rowVersion` is old. Use the one from the lock reply, or from the last saved draft |
| `422`, **Two or more schemas fit this document…** | The person must choose first. See [Choose the schema when several fit](#choose-the-schema-when-several-fit) |
| `422`, **This schema cannot be picked for this document** | Send a `schemaName` from `candidates`. For another type, see [Correct the document type](#correct-the-document-type) |
| `400`, **There is no active schema for the type…** | Send the document type, not the name of the schema, and check that the schema is turned on |
| `409`, **The type can only be changed while the document is in review** | The document is already approved, rejected or failed, or is still being processed |
| `423` after a page reload, with the user's own name | The old lock was not released. Add the `pagehide` part of Step 5. Otherwise, wait 90 seconds |
| The lock is lost while the person is typing | The heartbeat does not run, or always sends `userActive: false` |
| `400`, **Validation Error** | The request has a field that the server does not know. Send only the fields shown here |

## Next steps

- [Review documents through the API](../api/review-api): all review requests, also for assigning reviews.
- [Users and passwords](../api/users-and-passwords): invite reviewers.
