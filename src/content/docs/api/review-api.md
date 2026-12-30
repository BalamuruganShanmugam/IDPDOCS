---
title: "Review requests"
description: "Look up every review request: addresses, filters, fields, answers and errors."
sidebar:
  badge:
    text: "New"
    variant: "success"
---

Use this page to look up a review request. To build the screen step by step, with code, see [Build the review screen](../build-your-ui/review-screen).

**Who can do it:** **Manual Review Operator**, **Processing Supervisor** or **Tenant Administrator**. Every request needs a [sign-in token](../build-your-ui/sign-in#sign-in-without-a-ui).

## All requests

All addresses start with `/api/v1`.

| Task | Request | Body |
|---|---|---|
| List reviews | `GET /reviews` | See [filters](#list-reviews) |
| Count the reviews in the queue | `GET /reviews/stats` | |
| Read one review with its fields | `GET /reviews/{reviewId}/workspace` | |
| Lock | `POST /reviews/{reviewId}/lock` | Optional: `newSession` |
| Keep the lock | `POST /reviews/{reviewId}/lock/heartbeat` | `sessionId`, `lockGeneration`, `userActive` |
| Release the lock | `POST /reviews/{reviewId}/unlock` | `sessionId`, `reason` |
| Save a draft | `POST /reviews/{reviewId}/draft` | Same as approve, without `overrideReason` |
| Test the schema rules, save nothing | `POST /reviews/{reviewId}/validate` | `modifiedFields` |
| Approve | `POST /reviews/{reviewId}/approve` | See [Approve](#approve) |
| Reject | `POST /reviews/{reviewId}/reject` | `reason`, `notes`, `rowVersion`, `sessionId`, `lockGeneration` |
| Choose between schemas that fit | `POST /reviews/{reviewId}/schema` | `schemaName`, `rowVersion`, `sessionId`, `lockGeneration` |

These requests need **Processing Supervisor** or **Tenant Administrator**:

| Task | Request | Body |
|---|---|---|
| List people who can review | `GET /reviews/reviewers` | |
| Give a review to a person | `POST /reviews/{reviewId}/assign` | `reviewerId`, `notes`, `rowVersion` |
| Give it to someone else | `POST /reviews/{reviewId}/reassign` | `toReviewerId`, `reason`, `notes`, `rowVersion` |
| See what happened to a review | `GET /reviews/{reviewId}/history` | |

**Important:** Send only the fields shown. An unknown field gives `400 Validation Error`.

## List reviews

```http
GET /api/v1/reviews?status=NeedsReview&page=1&pageSize=10
Authorization: Bearer <token>
```

| Filter | Values |
|---|---|
| `status` | `NeedsReview`, `InReview`, `Approved`, `Rejected`, `Superseded` |
| `reason`, `assignedTo`, `search` | Optional text |
| `updatedFrom`, `updatedTo` | Dates |
| `sortBy` | `updatedAt`, `issueCount`, `confidence`, `documentName` |
| `sortDirection` | `asc` or `desc` |
| `page`, `pageSize` | `pageSize` can be up to 100 |

**Response:**

```json
{
  "items": [
    {
      "reviewId": "…",
      "documentName": "fabrikam-invoice.pdf",
      "documentType": "Invoice",
      "schemaName": "Invoice Processing",
      "reviewReason": "LowConfidence",
      "issueCount": 2,
      "confidence": 0.93,
      "reviewStatus": "NeedsReview",
      "updatedAt": "2026-12-28T09:10:00Z"
    }
  ],
  "totalCount": 1,
  "page": 1,
  "pageSize": 10,
  "hasMore": false
}
```

`confidence` is a number from 0 to 1 here. `0.93` means 93%.

## Read one review

`GET /reviews/{reviewId}/workspace` returns:

| Part | Contents |
|---|---|
| `review` | The document, schema, status, reason and `rowVersion` |
| `fields` | Each field with `fieldId`, `fieldName`, `fieldValue`, `confidence`, `validationStatus` and `required` |
| `approval` | `canApprove`, and `blockers`: the fields that still stop the approval |
| `summary` | How many fields are checked, missing and changed |
| `schemaChoice` | The schemas to choose from, or `null`. See [Choose the schema when several fit](../build-your-ui/review-screen#choose-the-schema-when-several-fit) |

## Lock and unlock

| Value | Meaning |
|---|---|
| 90 seconds | The lock ends after this time without a heartbeat |
| 30 seconds | How often to send the heartbeat |
| 20 minutes | The lock ends after this time without activity (`userActive`) |

The lock reply has a new `rowVersion`, a `sessionId` and a `lockGeneration`. Send all three with the next requests.

The `reason` of an unlock must be `exit`, `logout`, `pageClose` or `admin`. The answer is `204`, and the status goes back to `NeedsReview`.

## Approve

```http
POST /api/v1/reviews/{reviewId}/approve
Authorization: Bearer <token>
Content-Type: application/json

{
  "modifiedFields": [
    { "fieldId": "…", "fieldValue": "INV-10045", "action": "Correct" },
    { "fieldId": "…", "fieldValue": "2026-12-01", "action": "Validate" }
  ],
  "notes": "Fixed the invoice number.",
  "rowVersion": "…",
  "sessionId": "…",
  "lockGeneration": 1
}
```

**Response:** `200 OK` with `reviewStatus` and `documentStatus`. The server then sends the data to your destinations.

## Errors

| HTTP | Meaning | What to do |
|---|---|---|
| `400 Validation Error` | A field is wrong or unknown, or the reason for a rejection is empty | Send only the documented fields |
| `404` | No review with this ID | Check the ID |
| `409` | The review is not locked, was changed, or is already decided | Lock it, and send the newest `rowVersion` |
| `422 ReviewIncomplete` | Required fields are empty or not checked | Fill the fields in `errors`, for example `fields[TotalAmount]` |
| `422` with `NotANumber` or `NotADate` in `errors` | A number field holds no number, or a date field no date | Correct the values in `errors` |
| `422 ValidationRulesFailed` | A rule of the schema fails | Correct the values in `ruleIssues`, or send `overrideReason` if the user may do so |
| `423` | Someone else holds the lock. `lockedByName` has the name | Wait, or ask that person to leave the review |
