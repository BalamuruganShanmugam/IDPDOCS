---
title: "Handle errors"
description: "Show clear messages when something fails, repeat only what is safe, and stay within the limits."
sidebar:
  badge:
    text: "New"
    variant: "success"
---

The server does not send all errors in the same format. You will use one helper that understands every format, show errors next to the right input, and learn which requests you may repeat.

## Before you start

- You have `api.js` from [Sign-in and permissions](./sign-in#step-1-create-a-helper-for-all-requests). If you copied it some time ago, copy it again: it now understands every format on this page.
- For the example, sign in as a **Tenant Administrator**, because it creates a user.

## Step 1: Know what the helper gives you

When a request fails, `api` and `request` throw an error with these values:

| Value | What it is |
|---|---|
| `error.message` | A text that you can show to the user |
| `error.status` | The HTTP status, for example `409`. It is `0` when the server could not be reached |
| `error.details` | The full answer of the server, or `{}` when the answer was empty |

Use `status` and `details.title` in your code. Do not compare `message`, because the text can change.

If you write your own helper, for example in another language, it must handle these formats:

| Format | When you get it |
|---|---|
| `{ "title", "status", "detail", "errors" }` | Most errors. `detail` is the text for people. It can be missing |
| `{ "error" }` | Destinations, and some document requests |
| `{ "succeeded": false, "message", "errors" }` | A refused upload |
| `{ "Succeeded": false, "Message", "Errors" }` | Status `500`, and some `409` answers. The names start with a **capital letter** |
| Plain text | An upload without a file |
| Empty | Status `401`, `403`, `405` and `429`, and an unknown address |

**Important:** `GET /documents/{id}` answers `200` also when the document does not exist. The answer then has `"succeeded": false`. The helper turns this into a `404` error.

## Step 2: Show the error next to its input

`errors` can list each wrong value. It comes in two shapes:

```json
{ "errors": [{ "field": "roles", "message": "Pick at least one role" }] }
```

```json
{ "errors": { "page": ["The value 'x' is not valid."] } }
```

Put the code of Steps 2 and 3 in a file named `errors.js`. This function turns both shapes into one list:

```js
// Returns a list of { field, message }.
export function fieldErrors(error) {
  const errors = error.details?.errors ?? [];
  if (Array.isArray(errors)) {
    return errors.map((item) => (typeof item === 'string' ? { field: 'general', message: item } : item));
  }
  return Object.entries(errors).flatMap(([field, messages]) => messages.map((message) => ({ field, message })));
}
```

The field `general` means that the error belongs to the whole form.

This example creates a user. It has one place for general messages, and one next to the roles:

```html
<form id="user">
  <p id="message"></p>
  <input id="name" placeholder="Name">
  <input id="email" placeholder="Email">
  <select id="role">
    <option value="">Choose a role</option>
    <option value="ManualReviewOperator">Manual Review Operator</option>
  </select>
  <span data-error="roles"></span>
  <button>Create user</button>
</form>
```

```js
import { api } from './api.js';
import { fieldErrors } from './errors.js';

const $ = (id) => document.getElementById(id);

function showErrors(error) {
  $('message').textContent = error.message;
  for (const { field, message } of fieldErrors(error)) {
    const place = document.querySelector(`[data-error="${CSS.escape(field)}"]`);
    if (place) place.textContent = message;
  }
}

$('user').onsubmit = async (event) => {
  event.preventDefault();
  $('message').textContent = '';
  document.querySelectorAll('[data-error]').forEach((place) => { place.textContent = ''; });

  const role = $('role').value;
  try {
    await api('POST', '/admin/users', {
      name: $('name').value,
      email: $('email').value,
      roles: role ? [{ role, allSchemas: true, schemaIds: [] }] : [],
    });
    $('message').textContent = 'Created.';
  } catch (error) {
    showErrors(error);
  }
};
```

**Check:** Click **Create user** with the form empty. You see **Enter name and email on General tab** at the top and **Pick at least one role** next to the role. "General tab" is a part of the Bold IDP web app. If your UI has no such tab, show your own text for the field `general`.

## Step 3: Repeat only what is safe

Reading is always safe to repeat. This function repeats a request up to 3 times, but only when the server could not be reached:

```js
export async function retry(read, tries = 3) {
  for (let attempt = 1; ; attempt++) {
    try {
      return await read();
    } catch (error) {
      const temporary = [0, 502, 503, 504].includes(error.status);
      if (!temporary || attempt === tries) throw error;
      await new Promise((resolve) => setTimeout(resolve, attempt * 1000));
    }
  }
}
```

Use it like this: `const list = await retry(() => api('GET', '/documents'));`

**Caution:** Do not repeat `POST`, `PUT` or `DELETE` by yourself. When the answer was lost, the server may have done the work already. A repeated upload creates a second document. Load the list again and let the user decide.

## Step 4: Decide what the user must do

| Status | Meaning | What your UI does |
|---|---|---|
| `400` | A value is wrong | Show the message. Do not repeat the request unchanged |
| `401` | Not signed in, or the 8 hours are over | Open the sign-in page. The helper does this |
| `403` | The user may not do this | Hide the button. See [Show only what the user may use](./sign-in#step-4-show-only-what-the-user-may-use) |
| `404` | It does not exist, or the user may not see it | Go back to the list |
| `409` | It does not fit the present state, for example the name exists or the review was changed | Load the data again and show the message |
| `412` | Someone else saved the schema first | Load it again, then let the user repeat the change |
| `413` | The file is too large | Ask for a smaller file |
| `422` | Values are missing or break a rule | Show the messages from `fieldErrors`. For a review, failed rules are in `details.ruleIssues` |
| `423` | Someone else is working on this review | Show the review as read-only |
| `429` | Too many attempts | Wait one minute |
| `500` | A fault in the server | Show the reference. See [Report a server fault](#report-a-server-fault) |
| `502`, `503`, `504` | Your web server cannot reach the Bold IDP server | Try again in a minute |

## Limits

| Requests | Limit | When it is reached |
|---|---|---|
| Sign-in, invitation and password requests, counted together | 20 in one minute for each address | `429` with an empty answer, without `Retry-After`. Wait one minute |
| All other requests from your UI | None | — |
| Documents sent with an API key | 60 in one minute for each source, and more | `429` with `Retry-After`. See [Errors and rate limits](../api/errors) |

People who are already signed in are not affected by the first limit.

**Important:** The server counts for each address. If your own backend signs people in, all of them can share one address and reach the limit together. Send the address of the browser in the `X-Forwarded-For` header, as in [Connect your UI](./connect-your-ui#option-a-one-address).

## Report a server fault

A `500` answer does not say what went wrong, but it has a reference:

```json
{ "Succeeded": false, "Message": "An unexpected error occurred.", "Errors": ["Reference: 0HNR6B60F1R8D:00000001"] }
```

Show `error.details.Errors[0]` to the user. An administrator finds the cause in the server log by searching for the reference:

```bash
docker compose logs server | grep "0HNR6B60F1R8D:00000001"
```

## If something goes wrong

| You see | Cause and fix |
|---|---|
| The message is empty, or it is a whole web page | You use an older `api.js`. Copy it again |
| **One or more validation errors occurred.** | The request has a wrong or missing value. The names are in `details.errors`. A name that starts with `$` means that the JSON itself is wrong |
| **The server cannot be reached** but the server runs | The address is wrong, or the browser blocked the request. Look for `CORS` in the browser console, and see [Connect your UI](./connect-your-ui) |
| `415` | The body is not JSON, or the `Content-Type` header is missing |
| `400` for a file, but not for others | It is not a PDF, PNG or JPEG file |

## Next steps

- [Errors and rate limits](../api/errors): the codes of the server, and the API for programs.
- [Users and passwords through the API](../api/users-and-passwords)
