---
title: "Set up email and SFTP sources"
description: "Let the server fetch documents by itself from a mailbox or an SFTP folder."
sidebar:
  label: "Email and SFTP sources"
  badge:
    text: "New"
    variant: "success"
---

A **source** is a place where the server looks for new documents by itself. You will build a screen that adds an SFTP folder or a mailbox, tests it, and shows what was imported.

You need this page only if documents arrive by email or on an SFTP server. For uploads by people, see [Upload and track documents](./documents). For uploads by a program, see [Set up an API source](../api/api-source-setup).

## Before you start

- The user is a **Schema Designer** or a **Tenant Administrator** (`Integrations.Read` to view, `Integrations.Manage` to change).
- You have `api.js` from [Sign-in and permissions](./sign-in#step-1-create-a-helper-for-all-requests). If you copied it some time ago, copy it again. The older one hides the result of a failed test.
- `ApiIntake__DataProtectionKeysPath` is set on the server. It is a folder for the keys that protect saved passwords, so that they stay readable after a restart. See [Keys and licence](../admin-guide/configuration#keys-and-licence).
- For **SFTP**: the host, user name, and password or private key.
- For **IMAP**: the mail server, user name and password.
- For **Microsoft 365 and Gmail**: an administrator has registered an app once. See [Microsoft 365](../admin-guide/email/microsoft-365) or [Gmail](../admin-guide/email/gmail).

## How it works

1. The server checks each source on a schedule, for example every 5 minutes.
2. It imports PDF, PNG and JPG files. Other files are skipped.
3. It moves the email or file to another folder, so that it is not imported again.
4. The document goes through the same steps as an uploaded one.

## Step 1: Create the requests

Email and SFTP sources use the same requests, with a different address. Put this in a file named `sources.js`:

```js
import { api } from './api.js';

// kind is 'email-sources' or 'sftp-sources'.
export const listSources = (kind) => api('GET', `/${kind}`);
export const testSource = (kind, settings) => api('POST', `/${kind}/test`, settings);
export const createSource = (kind, settings) => api('POST', `/${kind}`, settings);
export const updateSource = (kind, id, settings) => api('PUT', `/${kind}/${id}`, settings);
export const deleteSource = (kind, id) => api('DELETE', `/${kind}/${id}`);

export const pauseSource = (kind, id) => api('POST', `/${kind}/${id}/pause`);
export const resumeSource = (kind, id) => api('POST', `/${kind}/${id}/resume`);
export const checkNow = (kind, id) => api('POST', `/${kind}/${id}/poll-now`);

// What was imported, skipped or failed, for all sources. Newest first.
export const listActivity = (page = 1) => api('GET', `/source-activity?page=${page}&pageSize=20`);
```

**Good to know:**

- **An update replaces all settings.** Send every setting again, not only the changed one. You can leave out the password: the saved one is kept, as long as the server and user name are the same.
- **`checkNow` does not wait.** It asks the server to check soon. A paused source is not checked.
- **Passwords are never returned.**

## Step 2: Choose the SFTP settings

```js
const settings = {
  name: 'Supplier files',
  host: 'sftp.example.com',
  port: 22,
  username: 'boldidp',
  authMethod: 'Password',
  password: 'env:SFTP_PASSWORD',
  sourceFolder: '/incoming',
  afterImport: 'Move',
  processedFolder: '/processed',
  failedFolder: '/failed',
  pollIntervalMinutes: 5,
  enabled: true,
};
```

| Setting | Values |
|---|---|
| `name` | At least 3 characters. Each SFTP source needs its own name |
| `authMethod` | `Password`, `PrivateKey` or `PasswordAndKey` |
| `password` | The password, or `env:NAME` for an [environment variable](./ai-and-variables#step-1-save-a-secret-as-a-variable) |
| `privateKey`, `privateKeyPassphrase` | The text of the key file, and its password if it has one. `env:NAME` does not work here |
| `hostKeyFingerprint` | The identity of the server. See Step 3 |
| `sourceFolder` | Starts with `/` |
| `includeSubfolders` | `true` to look in subfolders too |
| `afterImport` | `Move` to `processedFolder`, `Delete`, or `Leave` |
| `pollIntervalMinutes` | `1`, `5`, `15`, `30` or `60` |
| `enabled` | `true` starts it. `false` saves it as a draft. Start it later with `resumeSource` |

**Caution:** `Delete` removes the file from the SFTP server when Bold IDP has accepted it.

A file is imported when it has not changed for 30 seconds, so half-uploaded files are not taken.

## Step 3: Test the source

Always test before you save. A test imports nothing. For SFTP, it writes one small file to the folders and removes it again, to check that it may write there.

The test answers `200` also when it failed. Read `succeeded` and `checks`:

```json
{
  "succeeded": false,
  "hostKey": null,
  "hostKeyChanged": false,
  "checks": [
    { "name": "Host reachable", "status": "Failed", "detail": "Unable to reach host. The host name could not be resolved." }
  ]
}
```

For SFTP, `status` is `Passed`, `Warning` or `Failed`. For email, each check has `passed` with `true` or `false` instead.

**Check the identity of the SFTP server.** When the server was reached, `hostKey.fingerprint` holds its fingerprint. Show it to the user, who compares it with the one from the owner of the server. Then save it as `hostKeyFingerprint`. If the fingerprint changes later, the server stops importing, because it could be a different computer.

## Step 4: Choose the email settings

This example uses IMAP, which works with most mail servers:

```js
const settings = {
  name: 'Invoices mailbox',
  type: 'Imap',
  imapHost: 'imap.example.com',
  imapPort: 993,
  account: 'invoices@example.com',
  password: 'env:MAILBOX_PASSWORD',
  folder: 'INBOX',
  allowedSenders: ['@contoso.com', 'anna@example.com'],
  subjectContains: 'invoice',
  onlyUnread: true,
  afterImport: 'MarkReadAndMove',
  importedFolder: 'Processed',
  failedFolder: 'Failed',
  maxRetries: 3,
  pollIntervalMinutes: 5,
  enabled: true,
};
```

| Setting | Values |
|---|---|
| `type` | `Imap`, `Microsoft365` or `Gmail` |
| `allowedSenders` | Email addresses, or `@domain` for a whole company. Leave it out to accept everyone |
| `subjectContains` | Only emails with this text in the subject. Leave it out to accept all |
| `maxRetries` | `1`, `3` or `5` |
| `pollIntervalMinutes` | `5`, `15` or `60`. IMAP also accepts `1` |

What happens to an email after its import depends on the type. These values are for `onlyUnread: true`:

| `afterImport` | IMAP | Microsoft 365 | Gmail |
|---|---|---|---|
| `MarkReadAndMove` | Yes | Yes | |
| `MarkRead` | Yes | Yes | Yes |
| `Move` | Yes | Yes | |
| `Delete` (for good) | Yes | | |
| `MoveToDeletedItems` | | Yes | |
| `MarkReadAndArchive` | | | Yes |
| `Archive` | | | Yes |
| `MoveToTrash` | | | Yes |

With `onlyUnread: false`, the values that start with `MarkRead` are not allowed.

**Note:** To test an IMAP mailbox, always send the password. The test does not use the saved one.

## Step 5: Sign in to Microsoft 365 or Gmail

These mailboxes have no password setting. The user signs in at Microsoft or Google in a small window. Add this to `sources.js`:

```js
// provider is 'microsoft' or 'google'. Call this directly from a click, or the browser blocks the window.
export async function signInToMailbox(provider) {
  const popup = window.open('', '_blank', 'width=520,height=640');
  if (!popup) throw new Error('Allow pop-up windows for this page, then try again.');
  try {
    const body = { clientOrigin: window.location.origin };
    const { authorizationUrl, state } = await api('POST', `/email-sources/oauth/${provider}/start`, body);
    popup.location.href = authorizationUrl;

    for (let i = 0; i < 150; i += 1) { // 5 minutes
      await new Promise((resolve) => { setTimeout(resolve, 2000); });
      const result = await api('GET', `/email-sources/oauth/result?state=${encodeURIComponent(state)}`);
      if (result.status === 'Completed') return result; // connectionId and account
      if (result.status === 'Failed') throw new Error(result.error);
    }
    throw new Error('The sign-in took too long. Try again.');
  } catch (error) {
    popup.close();
    throw error;
  }
}
```

Then use the answer in the settings:

```js
const { connectionId, account } = await signInToMailbox('microsoft');
const settings = { name: 'Invoices mailbox', type: 'Microsoft365', connectionId, account, mailboxAddress: account, folder: 'Inbox' };
```

To let the user choose a folder instead of typing its name, get the list after the sign-in. The user needs the same permission as for adding a source. Add this to `sources.js`:

```js
// type is 'Microsoft365' or 'Gmail'. mailbox is only for a shared mailbox.
export function listFolders(type, connectionId, account, mailbox) {
  const query = new URLSearchParams({ type, connectionId, account });
  if (mailbox) query.set('mailbox', mailbox);
  return api('GET', `/email-sources/folders?${query}`);
}
```

The answer is a list of names. In Gmail, these are the labels. For IMAP, let the user type the name. The test in Step 3 says whether the folder exists.

Add the other settings from Step 4. For a shared mailbox, set `mailboxAddress` to its address.

This works only when:

- [`App__PublicUrl`](../admin-guide/configuration#web-app-address) is the address of **your UI**, and your web server forwards `/api`. Microsoft and Google send the user back to `<App__PublicUrl>/api/v1/email-sources/oauth/microsoft/callback` (or `google`).
- That address is registered in the app at Microsoft or Google.

`GET /email-sources/settings` says in `providers` whether `Microsoft365` and `Gmail` are ready. Hide the button when the value is `false`. Ignore the value of `Imap`: IMAP needs no preparation.

When a source has the status `NeedsAttention`, show `connectionError`. If the mail server could not be reached, the server keeps trying and the source becomes `Active` again by itself. If the sign-in was refused, let the user sign in again. Then send the new `connectionId` to `POST /email-sources/{id}/reconnect`.

## Step 6: Build the screen

This screen adds SFTP sources and shows all sources. For email, add a form with the settings from Step 4.

```html
<p id="message"></p>
<form id="new">
  <input id="name" placeholder="Name" required>
  <input id="host" placeholder="Host" required>
  <input id="username" placeholder="User name" required>
  <input id="password" type="password" placeholder="Password or env:NAME" autocomplete="off" required>
  <input id="sourceFolder" value="/incoming" required>
  <button id="test" type="button">Test</button>
  <button>Save and start</button>
</form>
<ul id="checks"></ul>
<label id="trust-row" hidden><input id="trust" type="checkbox"> I compared this fingerprint: <code id="fingerprint"></code></label>

<h2>Sources</h2>
<ul id="sources"></ul>

<h2>Activity</h2>
<button id="refresh" type="button">Refresh</button>
<table>
  <thead><tr><th>Time</th><th>Source</th><th>From</th><th>Subject</th><th>Result</th></tr></thead>
  <tbody id="activity"></tbody>
</table>
```

```js
import * as sources from './sources.js';

const $ = (id) => document.getElementById(id);
const say = (text) => { $('message').textContent = text; };
const KINDS = ['email-sources', 'sftp-sources'];

async function run(action) {
  try {
    await action();
  } catch (error) {
    const list = Array.isArray(error.details?.errors) ? error.details.errors : [];
    say(list.map((item) => item.message).join(' ') || error.message);
  }
}

function button(text, action) {
  const element = document.createElement('button');
  element.type = 'button';
  element.textContent = text;
  element.onclick = () => run(action);
  return element;
}

const readForm = () => ({
  name: $('name').value.trim(),
  host: $('host').value.trim(),
  port: 22,
  username: $('username').value.trim(),
  authMethod: 'Password',
  password: $('password').value,
  hostKeyFingerprint: $('trust').checked ? $('fingerprint').textContent : null,
  sourceFolder: $('sourceFolder').value.trim(),
  afterImport: 'Move',
  processedFolder: '/processed',
  failedFolder: '/failed',
  pollIntervalMinutes: 5,
  enabled: true,
});

async function test() {
  const result = await sources.testSource('sftp-sources', readForm());
  $('checks').replaceChildren(...result.checks.map((check) => {
    const line = document.createElement('li');
    line.textContent = `${check.name}: ${check.status}. ${check.detail ?? ''}`;
    return line;
  }));
  if (result.hostKey && result.hostKey.fingerprint !== $('fingerprint').textContent) {
    $('fingerprint').textContent = result.hostKey.fingerprint;
    $('trust').checked = false;
    $('trust-row').hidden = false;
  }
  say(result.succeeded ? 'The test passed.' : 'The test failed.');
}

async function showSources() {
  const rows = [];
  for (const kind of KINDS) {
    for (const item of await sources.listSources(kind)) {
      const row = document.createElement('li');
      const problem = item.lastError ?? item.connectionError ?? '';
      row.append(
        `${item.name}: ${item.status} ${problem} `,
        button('Check now', async () => { await sources.checkNow(kind, item.id); say('The server will check soon.'); }),
        button(item.enabled ? 'Pause' : 'Start', async () => {
          await (item.enabled ? sources.pauseSource : sources.resumeSource)(kind, item.id);
          await showSources();
        }),
        button('Delete', async () => {
          if (!confirm(`Delete ${item.name}? Imported documents stay.`)) return;
          await sources.deleteSource(kind, item.id);
          await showSources();
        }),
      );
      rows.push(row);
    }
  }
  $('sources').replaceChildren(...rows);
}

async function showActivity() {
  const { items } = await sources.listActivity();
  $('activity').replaceChildren(...items.map((item) => {
    const row = document.createElement('tr');
    const values = [new Date(item.occurredOn).toLocaleString(), item.sourceName, item.from, item.subject, `${item.result} ${item.detail}`];
    for (const value of values) row.insertCell().textContent = value;
    return row;
  }));
}

export async function refresh() {
  await showSources();
  await showActivity();
}

$('refresh').onclick = () => run(refresh);
$('test').onclick = () => run(test);
$('new').onsubmit = (event) => {
  event.preventDefault();
  run(async () => {
    await sources.createSource('sftp-sources', readForm());
    $('new').reset();
    $('trust-row').hidden = true;
    $('fingerprint').textContent = '';
    await showSources();
    say('Saved.');
  });
};
```

Call `refresh()` when the user opens the screen.

**Check:**

1. Enter a host that does not exist, such as `sftp.example.com`, and click **Test**. You see **Host reachable: Failed.** and the reason.
2. Enter your real SFTP server and test again. Compare the fingerprint, tick the box and click **Save and start**.
3. Put a PDF in the source folder. After the next check, it is in the activity list as **Imported**, and in your document list.

## Show the status

| Email `status` | SFTP `status` | Meaning |
|---|---|---|
| `Active` | `Running` | It is checked on schedule |
| `Paused` | `Paused` | It is not checked. Nothing is lost |
| | `Draft` | It was saved, but never started |
| | `Warning` | Several checks failed, or a file could not be moved. See `lastError` |
| `NeedsAttention` | | The sign-in was refused, or the mail server could not be reached 3 times in a row. See `connectionError` |
| | `Error` | It stopped. See `lastError`. Correct the settings, then start it again |

In the activity list, `from` is the sender of the email. For SFTP, it is the path of the file, and `subject` is always `SFTP`.

**Important:** The status does not show every problem at once. After a first failed check, an SFTP source stays `Running` and an email source stays `Active`, but the reason is in the activity list. The status changes after 3 failed checks in a row. So always test first, and check that the first document arrives.

## If something goes wrong

| Message or problem | Cause and fix |
|---|---|
| **This server is on a private network…** | The SFTP address is internal, such as `10.…` or `192.168.…`. Add it to `Sftp__AllowedPrivateServers__0` on the server |
| **… is not an allowed IMAP server address.** | The mail server is internal. Set `EmailIntake__Imap__AllowPrivateHosts` to `true` on the server. See [Email sources](../admin-guide/configuration#email-sources) |
| **The host, port or user name changed. Enter the password again.** | A saved password is never sent to another server. Send it with the update |
| **Another SFTP source already uses this name.** | Choose another name |
| **… sign-in is not configured.** | Set the client ID and secret on the server. See [Microsoft 365](../admin-guide/email/microsoft-365) or [Gmail](../admin-guide/email/gmail) |
| **This client origin is not allowed.** | `App__PublicUrl` is not the address of your UI |
| Nothing is imported | Check that the source is started, that the file is a PDF, PNG or JPG, and that the filters match |
| The same email is imported twice | Two servers are running. See the [Go-live checklist](./go-live#step-6-run-one-server-and-watch-it) |

Settings for private networks are in the [Configuration reference](../admin-guide/configuration#servers-on-a-private-network).

## Next steps

- [Build dashboard and monitoring screens](./dashboards)
- [Set up destinations](./destinations)
