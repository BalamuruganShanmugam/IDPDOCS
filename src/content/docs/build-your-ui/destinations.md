---
title: "Set up destinations and follow deliveries"
description: "Send approved documents to your own systems, see every delivery, and retry the ones that failed."
sidebar:
  label: "Destinations and deliveries"
  badge:
    text: "New"
    variant: "success"
---

A **destination** is a system that receives the values of approved documents. A **delivery** is one document sent to one destination. You will send documents to a small test receiver, and build a screen that shows each delivery and can retry it.

You need this page only if the server should push data to other systems. To read the values yourself, see [Upload documents and read results](./documents).

## Before you start

- To set up destinations, the user is a **Schema Designer** or a **Tenant Administrator** (permissions `Integrations.Read` and `Integrations.Manage`).
- To see deliveries, the user needs `Review.Read`. To retry one, the user needs `Review.Manage`, which only the **Tenant Administrator** has. Use a Tenant Administrator for this example.
- You have `api.js` from [Sign-in and permissions](./sign-in#step-1-create-a-helper-for-all-requests).
- Your server runs with Docker Compose. See [Start the server on your computer](./connect-your-ui#start-the-server-on-your-computer).

## How it works

1. A document is approved, by a person or automatically.
2. The server creates one delivery for each destination.
3. Within about 30 seconds, the server sends the values.
4. If that fails, it tries again, 3 times in total, about 30 seconds apart. Then the delivery stays failed until a person retries it.

| Type | `destinationType` | What the server does |
|---|---|---|
| REST API | `RESTWebhook` | Sends JSON or XML to a web address with `POST` |
| Database | `SqlDatabase` | Writes rows to SQL Server or PostgreSQL |
| SFTP | `SFTP` | Uploads a JSON, XML, CSV or Excel file, and the original PDF if you want |

`GET /integrations/destinations/supported-types` lists more types. Only these three work.

## Step 1: Start a test receiver

The receiver prints everything it gets. Save this as `receiver.mjs` next to `compose.yaml`:

```js
import { createServer } from 'node:http';

createServer((request, response) => {
  let body = '';
  request.on('data', (part) => { body += part; });
  request.on('end', () => {
    console.log(request.method, request.headers['idempotency-key'] ?? '', body);
    response.end('OK');
  });
}).listen(3200);
```

In `compose.yaml`, add the `receiver` service, and add the `Rest__…` line to the `environment` of `server`:

```yaml
services:
  server:
    environment:
      Rest__AllowedPrivateServers__0: receiver:3200

  receiver:
    image: node:22-alpine
    command: ["node", "/app/receiver.mjs"]
    volumes:
      - ./receiver.mjs:/app/receiver.mjs:ro
```

Start it, and leave the second command open to see what arrives:

```bash
docker compose up -d
docker compose logs -f receiver
```

**Important:** The server refuses addresses on a private network until you list them as `name:port`. That is what `Rest__AllowedPrivateServers__0` does. `__0` is the first server in the list. For a second one, add `__1`. It always refuses `localhost`. See [Servers on a private network](../admin-guide/configuration#servers-on-a-private-network).

## Step 2: Test and save a destination

Put this in a file named `destinations.js`:

```js
import { api } from './api.js';

const PATH = '/integrations/destinations';
const AUTH = { RESTWebhook: 'BearerToken', SqlDatabase: 'EnvironmentVariable', SFTP: 'SSHKey' };

export const listDestinations = () => api('GET', PATH);

// Checks the connection. Saves nothing and sends no document.
export const testDestination = (type, settings) =>
  api('POST', `${PATH}/test`, { destinationType: type, configurationJson: JSON.stringify(settings) });

// Sends one sample invoice.
export const sendSample = (type, settings) =>
  api('POST', `${PATH}/sample`, { destinationType: type, configurationJson: JSON.stringify(settings) });

export const createDestination = (name, type, settings) =>
  api('POST', PATH, {
    name,
    destinationType: type,
    configurationJson: JSON.stringify(settings),
    authMethod: AUTH[type],
    credentialRef: 'EnvironmentVariable',
    credentialPath: '',
    deliveryMode: 'OnApproval',
  });

// "changes" can hold name, configurationJson and isEnabled.
export const updateDestination = (destination, changes) =>
  api('PUT', `${PATH}/${destination.id}`, { ...changes, version: destination.version });

export const waitingDeliveries = async (id) => (await api('GET', `${PATH}/${id}/waiting-exports`)).count;

export const deleteDestination = (id) => api('DELETE', `${PATH}/${id}`);
```

The settings are different for each type. The server wants them as text, so the code uses `JSON.stringify`. These are the settings for a REST API:

| Setting | Value |
|---|---|
| `url` | The full address, for example `http://receiver:3200/documents`. Use `https://` outside your own network |
| `format` | `JSON` or `XML` |
| `authType` | `None`, `Bearer Token`, `API Key (Header)` (sent as `X-API-Key`), `Basic Auth` or `OAuth 2.0 Client Credentials` |
| `secret` | The token or key. For `Basic Auth`: `user:password` |
| `tokenUrl`, `clientId` | Only for OAuth. The token address must start with `https://` |
| `headers` | Optional. More headers, as JSON text: `JSON.stringify({ 'X-Team': 'ap' })` |

Both test requests answer `200` also when the test fails. Look at `result`: `Success` means that it worked. If not, show `message`.

**Check:** After `sendSample`, the receiver prints a `POST` line with the invoice `INV-SAMPLE-001`.

## Step 3: Choose the names your system expects

By default, the server sends all fields with their names from the schema. This is what the receiver gets for an invoice (shortened):

```json
{ "InvoiceNumber": "INV-1001", "InvoiceDate": "2026-12-01", "VendorName": "Contoso Ltd", "TotalAmount": "110.00", "LineItems": [] }
```

Numbers arrive as text, such as `"110.00"`. A field without a value is `null`.

To rename a field or leave it out, add `fieldMappings` to the settings. You set it for each schema, by its name:

```js
const settings = {
  url: 'http://receiver:3200/documents',
  format: 'JSON',
  authType: 'None',
  fieldMappings: JSON.stringify({
    'Invoice Processing': {
      InvoiceNumber: { name: 'number' },
      VendorAddress: { exclude: true },
    },
  }),
};
```

For a column of a table, write the table first: `LineItems.Quantity`. This setting works the same way for SFTP.

### Preview with a real document

Show the user a real document while they choose the names. Add this to `destinations.js`:

```js
// Approved documents, newest first, up to 20 for each schema.
export const listPreviewDocuments = () => api('GET', `${PATH}/preview-documents`);

export const getPreview = (documentId) => api('GET', `${PATH}/preview-documents/${documentId}`);
```

Each item of the list has `documentId`, `fileName` and `schemaName`. The `payload` of `getPreview` holds the data with the names from the schema. Your `fieldMappings` are not applied to it, so apply them in your UI: rename a field that has a `name`, and leave out a field with `exclude`. The list is empty until the first document is approved.

## Step 4: Read and retry deliveries

In the API, a delivery is called an **export**. Put this in a file named `deliveries.js`:

```js
import { api } from './api.js';

export function listDeliveries({ page = 1, status, documentId } = {}) {
  const query = new URLSearchParams({ page, pageSize: 20 });
  if (status) query.set('status', status);
  if (documentId) query.set('documentId', documentId);
  return api('GET', `/exports?${query}`); // items, page, pageSize and total
}

export const getHistory = async (id) => (await api('GET', `/exports/${id}/history`)).events;

export const retryDelivery = (id) => api('POST', `/exports/${id}/retry`);
```

| `status` | Meaning | Text for the user |
|---|---|---|
| `Pending`, `Queued` | It waits for its turn, or for the next try | Waiting |
| `Exporting` | The server is sending it now | Sending |
| `Exported` | Your system accepted it | Delivered |
| `Failed` | One try failed. The next one follows by itself | Waiting |
| `FailedPermanent` | All tries failed. A person must act | Failed |

- **`canRetry`** says whether to show a **Retry** button. It is `false` when the destination was deleted.
- **The reason of a failure** is in the history, in the `detail` of the event `ExportFailed`, for example `ConnectorFailure: The endpoint answered 500.` The `failureReason` of `GET /exports/{id}` has only a short code. It also stays after a retry worked.

### Show each try

To help a user find out why a delivery failed, show every try. Add this to `deliveries.js`:

```js
export const getAttempts = async (id) => (await api('GET', `/exports/${id}/attempts`)).attempts;
```

| Value | Meaning |
|---|---|
| `attemptNumber` | 1 for the first try |
| `result` | `Succeeded` or `Failed` |
| `failureReason` | Why the try failed, for example `The endpoint answered 500.` |
| `responseCode` | The status of a successful try, for example `200`. After a failure it can be `None`, so show `failureReason` instead |
| `startedAt`, `durationMs` | When the try started, and how long it took in milliseconds |

Each try also has `requestPayload`, the data that was sent, as text. It contains the values of the document, so show it only to people who may see them.

For totals, such as how many deliveries worked, use `GET /exports/monitoring`. The totals are in `metrics`.

## Step 5: Build the screen

```html
<p id="message"></p>
<h2>Destinations</h2>
<form id="new">
  <input id="name" placeholder="Name" required>
  <input id="url" placeholder="Address" required>
  <input id="token" type="password" placeholder="Token (optional)" autocomplete="off">
  <button id="test" type="button">Test</button>
  <button id="sample" type="button">Send sample</button>
  <button>Save</button>
</form>
<ul id="destinations"></ul>

<h2>Deliveries</h2>
<button id="refresh" type="button">Refresh</button>
<table>
  <thead><tr><th>Document</th><th>Destination</th><th>Status</th><th>Tries</th><th></th></tr></thead>
  <tbody id="deliveries"></tbody>
</table>
<ul id="history"></ul>
```

```js
import * as destinations from './destinations.js';
import * as deliveries from './deliveries.js';

const $ = (id) => document.getElementById(id);
const say = (text) => { $('message').textContent = text; };
const LABELS = { Exported: 'Delivered', Exporting: 'Sending', FailedPermanent: 'Failed' };

function button(text, action) {
  const element = document.createElement('button');
  element.type = 'button';
  element.textContent = text;
  element.onclick = () => run(action);
  return element;
}

async function run(action) {
  try {
    await action();
  } catch (error) {
    say(error.message);
  }
}

function readSettings() {
  const token = $('token').value;
  return { url: $('url').value.trim(), format: 'JSON', authType: token ? 'Bearer Token' : 'None', secret: token };
}

async function showDestinations() {
  const list = await destinations.listDestinations();
  $('destinations').replaceChildren(...list.map((item) => {
    const row = document.createElement('li');
    row.append(
      `${item.name} (${item.isEnabled ? 'active' : 'paused'}) `,
      button(item.isEnabled ? 'Pause' : 'Resume', async () => {
        await destinations.updateDestination(item, { isEnabled: !item.isEnabled });
        await showDestinations();
      }),
      button('Delete', async () => {
        const waiting = await destinations.waitingDeliveries(item.id);
        if (!confirm(`Delete ${item.name}? ${waiting} waiting deliveries will stop.`)) return;
        await destinations.deleteDestination(item.id);
        await refresh();
      }),
    );
    return row;
  }));
}

async function showDeliveries() {
  const { items } = await deliveries.listDeliveries();
  $('deliveries').replaceChildren(...items.map((item) => {
    const row = document.createElement('tr');
    const values = [item.documentName ?? 'Deleted document', item.destinationName, LABELS[item.status] ?? 'Waiting', item.attempts];
    for (const value of values) row.insertCell().textContent = value;
    const actions = row.insertCell();
    actions.append(button('History', () => showHistory(item.id)));
    if (item.canRetry) {
      actions.append(button('Retry', async () => {
        await deliveries.retryDelivery(item.id);
        say('The delivery will be sent again.');
        await showDeliveries();
      }));
    }
    return row;
  }));
}

async function showHistory(id) {
  const events = await deliveries.getHistory(id);
  $('history').replaceChildren(...events.map((event) => {
    const line = document.createElement('li');
    line.textContent = `${new Date(event.timestamp).toLocaleString()} ${event.event} ${event.detail ?? ''}`;
    return line;
  }));
}

export async function refresh() {
  await showDestinations();
  await showDeliveries();
}

$('refresh').onclick = () => run(refresh);
$('test').onclick = () => run(async () => say((await destinations.testDestination('RESTWebhook', readSettings())).message));
$('sample').onclick = () => run(async () => say((await destinations.sendSample('RESTWebhook', readSettings())).message));
$('new').onsubmit = (event) => {
  event.preventDefault();
  run(async () => {
    await destinations.createDestination($('name').value.trim(), 'RESTWebhook', readSettings());
    $('new').reset();
    say('Saved.');
    await refresh();
  });
};
```

Call `refresh()` when the user opens the screen.

**Check:**

1. Enter a name and the address `http://receiver:3200/documents`. Click **Test**, then **Save**.
2. Upload a clear invoice that is approved without a person. Wait about 30 seconds and click **Refresh**. The delivery is **Delivered**, and the receiver has printed the invoice.
3. Stop the receiver with `docker compose stop receiver` and upload the invoice again. After about 2 minutes, the delivery is **Failed**. **History** shows why.
4. Run `docker compose start receiver`, then click **Retry**. After about 30 seconds, the delivery is **Delivered**.

## Write a receiver for real use

- Answer with a status from `200` to `299` when you have stored the document. Any other status counts as a failure. Redirects are not followed.
- The same delivery can arrive twice, for example when your answer was lost. Each delivery has its own `Idempotency-Key` header, which stays the same on every try. Remember the keys, and ignore a key that you already have.
- The connection test sends a `HEAD` request, or a `GET` request if your receiver answers `405` or `501` to it. Answer these without storing anything.

## Write to a database

Use the type `SqlDatabase` and these settings:

| Setting | Value |
|---|---|
| `dbType` | `SQL Server` or `PostgreSQL` |
| `server`, `database` | The address and the name of the database |
| `user`, `secret` | The database user and its password |
| `schema` | Optional. The default is `dbo` for SQL Server and `public` for PostgreSQL |
| `trustServerCertificate` | `true` only for a SQL Server with a self-signed certificate |
| `schemaMappings` | Optional. The table for each schema. See the example |

```js
const settings = {
  dbType: 'SQL Server',
  server: 'db.example.com',
  database: 'invoices',
  user: 'bold_idp',
  secret: 'env:DB_PASSWORD',
  schemaMappings: JSON.stringify({
    'Invoice Processing': {
      table: 'Invoices',
      columnMap: JSON.stringify({ InvoiceNumber: 'InvoiceNo' }), // field: column
      excludedFields: JSON.stringify(['VendorAddress']),
    },
  }),
};
```

- **Tables are created for you.** The first delivery creates the table `Invoices`. Each table of the schema gets its own table, for example `Invoices_LineItems`. The column `IdpDocumentId` connects the rows to the document.
- **To use a table that you already have,** add `expectExisting: 'true'` next to `table`, and list every column in `columnMap`.
- **To let the user choose a table from a list,** see [Choose a table from a list](#choose-a-table-from-a-list).
- **The sample writes nothing.** For a database, `sendSample` only checks that the rows would fit.

**Important:** A database destination is saved also when the connection does not work. Call `testDestination` before you save.

### Choose a table from a list

The server can read the tables and columns of the database. Add this to `destinations.js`:

```js
const askDatabase = (action, settings, schemaName) =>
  api('POST', `${PATH}/database/${action}`, {
    destinationType: 'SqlDatabase',
    configurationJson: JSON.stringify(settings),
    schemaName,
  });

// All tables: name, and managed (true when Bold IDP created the table).
export const listTables = (settings) => askDatabase('tables', settings);

// The table that schemaMappings names for this schema.
export const inspectTable = async (settings, schemaName) => (await askDatabase('inspect', settings, schemaName)).main;
```

Use them in this order:

1. The user enters the connection. Call `listTables(settings)` and show the names.
2. The user chooses a table. Put its name in `schemaMappings`, then call `inspectTable(settings, 'Invoice Processing')`.
3. Look at the answer:

| Value | Meaning |
|---|---|
| `exists` | `false`: the first delivery creates the table |
| `managed` | `false` for a table that exists: it is your own table. Add `expectExisting: 'true'` |
| `columns` | The columns. Each has a `name`, a `type`, and `required` |

A column with `required: true` must get a value. Connect a field to it in `columnMap`. Otherwise, the delivery fails.

For a destination that is already saved, the password is not in the settings. Send its ID as `destinationId` in the same request, and the server uses the saved password.

## Send files with SFTP

Use the type `SFTP` and these settings:

| Setting | Value |
|---|---|
| `host`, `port`, `username` | The server and the user. The port is normally `22` |
| `authType` | `Password`, `SSH Key` or `SSH Key + Passphrase` |
| `secret` | The password, or the full text of the private key |
| `passphrase` | Only for `SSH Key + Passphrase` |
| `destDir` | The folder on the server. It must start with `/` |
| `createFolderIfMissing` | `true` to create the folder when you save |
| `format` | `JSON`, `XML`, `CSV` or `Excel` |
| `namingPattern` | The file name, for example `{docType}_{id}_{date:yyyyMMdd_HHmmss}.{ext}` |
| `includeOriginalPdf` | `true` to send the original document too |
| `hostKeyFingerprint` | The key of the server that the user accepted. See below |

An SFTP server proves who it is with a **host key**. A person must accept this key once:

1. Call `testDestination`. For a new server, the answer has `hostKeyStatus: "Unknown"` and the key in `hostKey`.
2. Show the key and ask the user to compare it with the one from the owner of the server.
3. When the user accepts, add the key to the settings as `hostKeyFingerprint`, then test again and save.

**Caution:** `hostKeyStatus: "Changed"` means that the server shows another key than before. Someone may be pretending to be the server. Do not accept the new key before the owner confirms it.

## Keep passwords safe

You can send a password or token in `secret`. The server encrypts it and never shows it again. It is better to save it once under a name and use the name everywhere:

```js
await api('POST', '/integrations/environment-variables', { name: 'DB_PASSWORD', value: password });
// then use  secret: 'env:DB_PASSWORD'
```

The name can have only capital letters, digits and underscores.

## Change, pause or delete a destination

- **Change:** Read the destination, change its settings, and send all of them back as `configurationJson`. Secrets come back empty, and `savedSecrets` lists which ones are saved. Send them back empty to keep them. If the address or user name changes, the user must enter the secret again.
- **Pause:** Send `isEnabled: false`. New deliveries wait and are sent when you turn the destination on again.
- **Delete:** Waiting deliveries stop and cannot be retried.
- **Older documents:** A new destination gets only documents that are approved from now on. To send an older one, see [Send an older document to a new destination](./documents#step-8-send-an-older-document-to-a-new-destination).

Do not use these parts of the API. They do not work yet: `POST /integrations/destinations/{id}/deliver`, and the values `status`, `lastTestResult`, `lastDeliveryAtUtc` and `totalDocumentsDelivered` of a destination. Use `/exports` instead.

## If something goes wrong

| You see | Cause and fix |
|---|---|
| **This server is on a private network. Ask an administrator to allow it.** | Add `name:port` to `Rest__AllowedPrivateServers__0` or `Sftp__AllowedPrivateServers__0`, exactly as in the address, and restart the server. See [Servers on a private network](../admin-guide/configuration#servers-on-a-private-network) |
| **This server address is not allowed.** | The address is `localhost` or another address that is always refused. In Docker, use the service name, such as `receiver` |
| `400` when you save a REST or SFTP destination | The server checks the connection first. The message says what failed |
| `400`, **The address or user name changed…** | Ask the user for the password or token again |
| `400`, **Could not list the tables. Check the connection.** | The server, the database name, the user or the password is wrong. `testDestination` tells you more |
| `400`, **Table name is not valid.** | `schemaMappings` has no table for this schema. Choose a table first |
| `409`, **A destination with this name already exists** | Choose another name |
| `409`, **Same database already added in the destination…** | Two destinations would write to the same table. Choose another table or database |
| `409`, `ExportNotRetryable` | The delivery did not fail, or its destination was deleted. Show the button only when `canRetry` is `true` |
| `409`, **Someone else changed this destination…** | It was changed after you read it. Load the list again, then repeat the change |
| A document is approved, but has no delivery | There was no destination when it was approved. See **Older documents** above |
| A delivery stays **Waiting** | The destination is paused |
| `403` | The user lacks a permission. See [Before you start](#before-you-start) |

## Next steps

- [Database destinations in the web app](../user-guide/integrations/database-destinations): the same table settings, with pictures.
- [Handle errors](./errors)
