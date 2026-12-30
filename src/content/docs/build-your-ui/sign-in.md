---
title: "Sign-in and permissions in your UI"
description: "Let people sign in to your UI, keep them signed in, and show only what they may use."
sidebar:
  label: "Sign-in and permissions"
  badge:
    text: "New"
    variant: "success"
---

You will add sign-in to your UI. When you finish, people can sign in and out, a new user can choose a password, and each person sees only the parts they may use.

## Before you start

- Your UI can reach the server. See [Connect your UI](./connect-your-ui).
- You have the email and password of a user, such as the first administrator.

## How sign-in works

1. Your UI sends the email and password to the server.
2. The server returns a **token** and the user's **permissions**.
3. Your UI sends the token with every request.
4. After **8 hours** the token stops working and the user signs in again. It cannot be renewed.

## Step 1: Create a helper for all requests

Put this in a file named `api.js`. It adds the token to each request, sends people to your sign-in page when their token is no longer valid, and turns every kind of error into one readable message.

```js
export const getToken = () => sessionStorage.getItem('token');

// Sends a request and returns the raw response. Use it for files.
export async function request(method, path, body, extraHeaders = {}) {
  const headers = { ...extraHeaders };
  if (getToken()) headers.Authorization = `Bearer ${getToken()}`;
  if (body && !(body instanceof FormData)) {
    headers['Content-Type'] = 'application/json';
    body = JSON.stringify(body);
  }

  let response;
  try {
    response = await fetch(`/api/v1${path}`, { method, headers, body });
  } catch {
    throw makeError('The server cannot be reached. Check your connection.', 0);
  }

  // A 401 with a token means that the token is no longer valid.
  if (response.status === 401 && getToken()) {
    sessionStorage.clear();
    window.location.assign('/sign-in');
  }
  if (!response.ok) throw await readError(response);
  return response;
}

// Sends a request and returns the JSON answer.
export async function api(method, path, body, extraHeaders) {
  const response = await request(method, path, body, extraHeaders);
  const text = await response.text();
  const answer = text ? JSON.parse(text) : null;
  // An unknown document answers 200 with "succeeded": false and a message.
  // A failed connection test has no message: it is a normal answer.
  if (answer?.succeeded === false && answer.message) throw makeError(answer.message, 404, answer);
  return answer;
}

const makeError = (message, status, details = {}) => Object.assign(new Error(message), { status, details });

// Used when the server sends no text for people.
const MESSAGES = {
  401: 'Please sign in.',
  403: 'You do not have permission to do this.',
  404: 'This was not found. It may have been deleted.',
  413: 'The file is too large.',
  429: 'Too many attempts. Wait a minute and try again.',
  502: 'The server is not available. Try again in a minute.',
  503: 'The server is not available. Try again in a minute.',
  504: 'The server is not available. Try again in a minute.',
};

async function readError(response) {
  const text = await response.text();
  let details = {};
  let plainText = '';
  try {
    details = JSON.parse(text) ?? {};
  } catch {
    if (response.headers.get('Content-Type')?.startsWith('text/plain')) plainText = text;
  }
  const message = details.detail || details.message || details.Message || details.error || plainText
    || MESSAGES[response.status] || details.title || `The request failed (${response.status}).`;
  return makeError(message, response.status, details);
}
```

**Note:** `sessionStorage` keeps the token until the browser tab is closed. Any script on your page can read it, so load scripts only from sources you trust.

## Step 2: Sign in and out

Put the code of Steps 2, 3 and 4 in a file named `auth.js`:

```js
import { api } from './api.js';

export async function signIn(email, password) {
  const answer = await api('POST', '/auth/login', { email, password });
  sessionStorage.setItem('token', answer.accessToken);
  sessionStorage.setItem('user', JSON.stringify(answer.user));
  return answer.user;
}

export async function signOut() {
  await api('POST', '/auth/logout').catch(() => {});
  sessionStorage.clear();
  window.location.assign('/sign-in');
}
```

The answer looks like this. Some fields are left out here:

```json
{
  "accessToken": "…",
  "expiresOn": "2026-12-30T16:02:08Z",
  "user": {
    "userId": "4d0379d4-fa5d-48d1-951d-b163f655fde4",
    "userName": "Priya Raman",
    "email": "priya@example.com",
    "roles": ["ManualReviewOperator"],
    "permissions": ["Review.Read", "Review.Work"]
  }
}
```

**Check:** sign in with a wrong password. Your UI shows **Email or password is incorrect.** Then sign in with the right one.

## Step 3: Keep the user signed in after a page reload

When your UI opens, ask the server who is signed in:

```js
export async function currentUser() {
  if (!sessionStorage.getItem('token')) return null;
  const { user } = await api('GET', '/auth/session');
  sessionStorage.setItem('user', JSON.stringify(user));
  return user;
}
```

This also picks up changes, for example when an administrator gave the user another role. If the token is no longer valid, the helper opens your sign-in page.

A token stops working when:

- 8 hours have passed;
- the user signed out;
- an administrator disabled the user.

## Step 4: Show only what the user may use

Use `permissions`, not role names, to decide what to show:

```js
export function can(permission) {
  const user = JSON.parse(sessionStorage.getItem('user') || '{}');
  return (user.permissions || []).includes(permission);
}

// Example: show the upload button only to people who may upload.
document.getElementById('upload-button').hidden = !can('Documents.Upload');
```

| Part of your UI | Show it when the user has |
|---|---|
| Document list and document page | No permission needed: every signed-in user |
| Upload and delete documents | `Documents.Upload` |
| Change the document type, process again | `Documents.Classify` |
| Review queue | `Review.Read` |
| Check, approve and reject | `Review.Work` |
| Assign a review to someone | `Review.Assign` |
| Schemas | `Schema.Read` to view, `Schema.Manage` to change |
| Destinations and sources | `Integrations.Read` to view, `Integrations.Manage` to change |
| Dashboards and analytics | `Analytics.Read` |
| Users | `Admin.Users.Manage` |
| AI settings | `Admin.Ai.Manage` |

These are the permissions of each role:

| Role | Permissions |
|---|---|
| `TenantAdmin` | All |
| `SchemaDesigner` | `Schema.Read`, `Schema.Manage`, `Integrations.Read`, `Integrations.Manage`, `Analytics.Read` |
| `DocumentProcessor` | `Documents.Upload`, `Documents.Classify` |
| `ManualReviewOperator` | `Review.Read`, `Review.Work` |
| `ProcessingSupervisor` | `Review.Read`, `Review.Work`, `Review.Assign`, `Review.Audit.Read`, `Review.Override`, `Documents.Classify`, `Analytics.Read` |

A user can have several roles. Their permissions are then added together.

**Note:** Hiding a button is only for convenience. The server checks the permission again on every request and answers `403` when it is missing.

## Step 5: Add the invitation page

A new user gets a link to `/accept-invitation?token=…` in your UI. On that page, first check the link, then save the password. Nobody is signed in yet.

```js
import { api } from './api.js';

const token = new URLSearchParams(window.location.search).get('token');

// When the page opens: is the link still good?
export async function checkInvitation() {
  const invitation = await api('POST', '/auth/invitations/inspect', { token });
  if (invitation.status !== 'Valid') throw new Error('This link is not valid any more. Ask for a new one.');
  return invitation; // contains name and email, to greet the user
}

// When the user sends the form
export async function acceptInvitation(password, confirmPassword) {
  await api('POST', '/auth/invitations/accept', { token, password, confirmPassword });
  window.location.assign('/sign-in');
}
```

A password needs at least 8 characters, with a letter and a number.

## Step 6: Add the password reset pages

You need two small pages:

| Page | Request |
|---|---|
| **Forgot password**: asks for the email | `POST /api/v1/auth/forgot-password` with `{ "email" }` |
| **`/reset-password?token=…`**: asks for a new password | `POST /api/v1/auth/reset-password` with `{ "token", "password", "confirmPassword" }` |

The first request always gives the same answer, also when the email is unknown. Show a message such as "If this email has an account, we sent a link."

The second page works like the invitation page in Step 5. To check the link first, use `POST /api/v1/auth/password-reset/inspect`.

**Important:** The server sends these emails only when an email server is set up. See [First administrator and email](../admin-guide/configuration#first-administrator-and-email). Without it, an administrator can get the links through the API. See [Users and passwords](../api/users-and-passwords#get-the-invitation-link-yourself).

## Sign in without a UI

To try requests before your UI exists, sign in with any HTTP tool:

```http
POST /api/v1/auth/login
Content-Type: application/json

{ "email": "admin@example.com", "password": "<password>" }
```

Take `accessToken` from the answer, and send it with every other request:

```http
Authorization: Bearer <accessToken>
```

The token works for 8 hours. A key for programs that lasts longer is planned.

## If something goes wrong

| You see | Cause and fix |
|---|---|
| `400 LoginInvalid` | The email or password is missing |
| `401 LoginFailed` | The email or password is wrong, or the user is disabled |
| `401` on every request | The token is missing or wrong. The header must be `Authorization: Bearer <token>`, with one space |
| `403` with an empty answer | The user is signed in but has no permission. Check the table in Step 4 |
| `429` on sign-in | More than 20 sign-in or password requests in one minute from one address. If this happens to many people at once, check the `X-Forwarded-For` line in [Connect your UI](./connect-your-ui#option-a-one-address) |
| Everyone must sign in again after a server restart | The server uses the in-memory database. Set up [a database](../admin-guide/configuration#database-and-storage) |

## Next steps

- [Handle errors](./errors): what the helper gives you, and what to do with it.
- [Upload and track documents](./documents)
- [Users and passwords through the API](../api/users-and-passwords): invite people and give them roles.
