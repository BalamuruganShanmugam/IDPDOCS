---
title: "Users and passwords through the API"
description: "Invite users, let them set a password, and reset passwords without the web app."
sidebar:
  badge:
    text: "New"
    variant: "success"
---

Use these requests to invite people and to manage their accounts from your own UI or a program. Requests for a Tenant Administrator need a [sign-in token](../build-your-ui/sign-in#sign-in-without-a-ui).

The pages where a person chooses a password are in [Sign-in and permissions](../build-your-ui/sign-in#step-5-add-the-invitation-page), with code.

| Task | Request |
|---|---|
| List users | `GET /api/v1/admin/users` |
| Invite a user | `POST /api/v1/admin/users` |
| Get an invitation link | `POST /api/v1/admin/users/{id}/invitation-link` |
| Get a password reset link | `POST /api/v1/admin/users/{id}/password-reset-link` |
| Disable or enable a user | `POST /api/v1/admin/users/{id}/disable` or `/enable` |

## Invite a user

Creates the user and sends an invitation email (if email is set up).

```http
POST /api/v1/admin/users
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Priya Raman",
  "email": "priya@example.com",
  "roles": [
    { "role": "ManualReviewOperator", "allSchemas": true, "schemaIds": [] }
  ]
}
```

**Role values:** `TenantAdmin`, `SchemaDesigner`, `DocumentProcessor`, `ManualReviewOperator`, `ProcessingSupervisor`.

To limit a role to some document types, set `"allSchemas": false` and list the schema IDs. Get the IDs from `GET /api/v1/admin/users/schema-options`.

**Response:** `201 Created` with the user.

```json
{
  "id": "6f1c…",
  "name": "Priya Raman",
  "email": "priya@example.com",
  "status": "Invited",
  "roles": [{ "role": "ManualReviewOperator", "allSchemas": true, "schemaIds": [] }],
  "invitationExpiresOn": "2027-01-04T09:00:00Z",
  "invitationDelivery": "NotConfigured"
}
```

`invitationDelivery` is `NotConfigured` when email is not set up. Then get the link yourself (next step). The invitation is valid for 14 days.

**Common errors:** `400 UserInvalid`. The `errors` list says what is wrong, for example a missing name, no role, or `Email already exists in this tenant`.

## Get the invitation link yourself

Do this when email is not set up, or the email did not arrive.

```http
POST /api/v1/admin/users/{id}/invitation-link
Authorization: Bearer <token>
```

**Response:**

```json
{ "acceptUrl": "https://idp.example.com/accept-invitation?token=…", "expiresOn": "2027-01-04T09:00:00Z" }
```

Send the link to the user in a safe way.

**Note:** The link opens `/accept-invitation` at the address in the server setting [`App__PublicUrl`](../admin-guide/configuration#web-app-address). With your own UI, [add that page](../build-your-ui/sign-in#step-5-add-the-invitation-page). Without a UI, take the `token` from the link and use the [requests without sign-in](#requests-without-sign-in).

## Get a password reset link yourself

```http
POST /api/v1/admin/users/{id}/password-reset-link
Authorization: Bearer <token>
```

The answer has the same form: `acceptUrl` and `expiresOn`. A reset link is valid for 24 hours.

## Requests without sign-in

Anyone with a valid link can use these. All are `POST` requests, and `token` is the value from the link.

| Request | Body | Answer |
|---|---|---|
| `/api/v1/auth/invitations/inspect` | `token` | `status`, `name`, `email`, `expiresOn`. A wrong or used link has the status `Invalid`, without name and email |
| `/api/v1/auth/invitations/accept` | `token`, `password`, `confirmPassword` | `email`. The user can now sign in |
| `/api/v1/auth/forgot-password` | `email` | Always `202 Accepted`, so nobody can learn which emails exist |
| `/api/v1/auth/password-reset/inspect` | `token` | Whether the link is still valid |
| `/api/v1/auth/reset-password` | `token`, `password`, `confirmPassword` | `email` |

A password needs at least 8 characters, with a letter and a number.

**Common errors:** `400 InvitationInvalid` and `400 PasswordResetInvalid`. The `detail` says why: the link is wrong, used or expired, the passwords do not match, or the password breaks the rule. For a bad link, get a new one.

## Other user requests

| Request | What it does |
|---|---|
| `GET /api/v1/admin/users/{id}` | Read one user. |
| `PUT /api/v1/admin/users/{id}` | Change name, email, roles or status. Body: `name`, `email`, `roles`, `status`. |
| `POST /api/v1/admin/users/{id}/resend-invitation` | Send the invitation email again. Only for users who are still `Invited`; otherwise `409 UserConflict`. |
| `POST /api/v1/admin/users/{id}/reset-password` | Send a reset email. Returns `delivery` and `expiresOn`. |
| `DELETE /api/v1/admin/users/{id}` | Delete the user. Returns `204`. |

**Common errors:** `404 UserNotFound`, `409 UserConflict`.

**Note:** In these replies the error code is in `title`, for example `"title": "UserInvalid"`. A `403` (role not allowed) has an empty body.
