---
title: "Set up schemas"
description: "Create a document type, choose its fields, and decide when documents are approved automatically."
sidebar:
  badge:
    text: "New"
    variant: "success"
---

A **schema** describes one type of document: how the server recognises it, and which values it reads. You will create a schema for delivery notes, test it with a document, and build a small screen to change its fields.

A new server already has 8 schemas, including invoices, receipts and purchase orders. Create your own only when none of them fits.

## Before you start

- The user is a **Schema Designer** or a **Tenant Administrator** (permissions `Schema.Read` and `Schema.Manage`).
- You have `api.js` from [Sign-in and permissions](./sign-in#step-1-create-a-helper-for-all-requests).
- You have a test document. In any text editor, write these lines and save them as `delivery-note.pdf`:

```text
DELIVERY NOTE
Northwind Logistics
Delivery Note Number: DN-5001
Delivery Date: 2026-12-15
Customer Name: Fabrikam Inc
Total Weight: 125.5
```

## Step 1: List and create schemas

Put the code of Steps 1 to 4 in a file named `schemas.js`:

```js
import { api } from './api.js';

export async function listSchemas() {
  const answer = await api('GET', '/schema-packages');
  return answer.items; // each has id, schemaName, documentType, source, status and fieldCount
}

export const getSchema = (id) => api('GET', `/schema-packages/${id}`);

export const createSchema = (name, documentType) =>
  api('POST', '/schema-packages', { packageName: name, documentCategory: documentType });
```

For the example, call `createSchema('Delivery Notes', 'Delivery Note')`. The new schema is active at once and has one sample field, which you replace in the next step.

| Value | Meaning |
|---|---|
| `summary.id` | The ID of the schema. You need it in every later request |
| `summary.packageVersion` | The version, for example `1.0.0`. It changes with every save |
| `summary.source` | `System` for a built-in schema, `TenantDefined` for your own |

## Step 2: Save the fields

You always send the full list of fields. A field that is not in the list is removed.

```js
export function saveFields(current, fields, confirmed = false) {
  const { schemaName, documentType, rules } = current.schema;
  const headers = { 'If-Match': `"${current.summary.packageVersion}"` };
  if (confirmed) headers['X-Confirm-Breaking-Changes'] = 'true';
  return api('PUT', `/schema-packages/${current.summary.id}/schema`, { schemaName, documentType, fields, rules }, headers);
}
```

`If-Match` holds the version that the user started from. If someone else saved in the meantime, the server refuses with `412`, so nobody's work is overwritten.

These are the fields for the example:

```js
export const deliveryNoteFields = [
  { name: 'DeliveryNoteNumber', dataType: 'string', required: true, hints: ['Delivery Note No'], displayOrder: 1 },
  { name: 'DeliveryDate', dataType: 'date', required: true, hints: [], displayOrder: 2 },
  { name: 'CustomerName', dataType: 'string', required: true, hints: ['Customer'], displayOrder: 3 },
  { name: 'TotalWeight', dataType: 'number', required: false, hints: [], displayOrder: 4 },
];
```

| Value | Meaning |
|---|---|
| `name` | The name of the field. Use the label on your documents without spaces: `Delivery Date` becomes `DeliveryDate` |
| `dataType` | `string`, `number`, `decimal`, `integer`, `date`, `boolean`, `table` or `object` (a group of fields) |
| `required` | `true`: without this value, a person must check the document |
| `hints` | Other labels for the same value, for example `Delivery Note No` |
| `displayOrder` | The position in the list |
| `confidenceThreshold` | Optional. See [Step 4](#step-4-choose-when-a-person-must-check) |
| `children` | For `table`: its columns. For `object`: its fields. Each has the same values as a field |

Two fields cannot have the same name. Large and small letters count as the same.

## Step 3: Tell the server how to recognise the document

The server compares each new document with all active schemas and gives each schema a score. The best score wins. The score has two halves:

- **Fields:** how many of the field names it finds as labels in the document. Names in `hints` do not count here.
- **Keywords:** whether a keyword of the schema is in the document. A keyword can give up to 50 points. Without a `weight`, it gives 40.

```js
export function saveRecognition(current, keywords, minimumScore) {
  const classifier = {
    ...current.classifier,
    keywords: keywords.map((term) => ({ term })),
    minimumMatchScore: minimumScore,
  };
  return api('PUT', `/schema-packages/${current.summary.id}/classifier`, classifier, {
    'If-Match': `"${current.summary.packageVersion}"`,
  });
}
```

Choose words that are on every document of this type and on no other type, such as its title. For the example, use `saveRecognition(schema, ['Delivery Note'], 70)`. With all four labels found, the document gets 50 + 40 = 90.

**Caution:** Without a good keyword, a document can be read with the wrong schema, or always go to review.

## Step 4: Choose when a person must check

The server approves a document automatically when all of these are true:

- the score from Step 3 reaches `minimumMatchScore`, and no other schema has nearly the same score;
- every required field has a value;
- the confidence of each required value reaches the threshold of its field;
- number fields hold numbers, date fields hold dates, and no rule of the schema fails;
- no value was filled in by AI.

Otherwise, the document waits for a person. The threshold is 85% unless you set another one for the field:

```js
export const withThreshold = (fields, name, threshold) =>
  fields.map((field) => (field.name === name ? { ...field, confidenceThreshold: threshold } : field));
```

Use a whole number from 50 to 100. The server refuses other numbers. A higher number sends more documents to a person. For fields that are not required, the threshold does not stop the automatic approval.

## Step 5: Build the screen

This screen creates the example, lists the schemas, and lets the user change fields:

```html
<p id="message"></p>
<button id="example" type="button">Create "Delivery Notes"</button>
<select id="schema"></select>
<form id="editor">
  <table>
    <thead><tr><th>Name</th><th>Type</th><th>Required</th><th>Confidence %</th><th></th></tr></thead>
    <tbody id="fields"></tbody>
  </table>
  <button id="add" type="button">Add field</button>
  <button>Save</button>
</form>
```

```js
import * as schemas from './schemas.js';

const $ = (id) => document.getElementById(id);
const say = (text) => { $('message').textContent = text; };
let current = null; // the schema on the screen

function addRow(field) {
  const row = document.createElement('tr');
  row.field = field; // keeps the values that this screen does not show, such as "id" and "hints"
  row.innerHTML = `
    <td><input class="name" required></td>
    <td><select class="type">${['string', 'number', 'decimal', 'integer', 'date', 'boolean', 'table', 'object']
      .map((type) => `<option>${type}</option>`).join('')}</select></td>
    <td><input class="required" type="checkbox"></td>
    <td><input class="threshold" type="number" min="50" max="100" placeholder="85"></td>
    <td><button class="remove" type="button">Remove</button></td>`;
  row.querySelector('.name').value = field.name;
  row.querySelector('.type').value = field.dataType;
  row.querySelector('.required').checked = field.required;
  row.querySelector('.threshold').value = field.confidenceThreshold ?? '';
  row.querySelector('.remove').onclick = () => row.remove();
  $('fields').append(row);
}

const readRows = () => [...$('fields').children].map((row, index) => ({
  ...row.field,
  name: row.querySelector('.name').value.trim(),
  dataType: row.querySelector('.type').value,
  required: row.querySelector('.required').checked,
  confidenceThreshold: Number(row.querySelector('.threshold').value) || null,
  displayOrder: index + 1,
}));

async function show(id) {
  current = await schemas.getSchema(id);
  $('fields').replaceChildren();
  current.schema.fields.forEach(addRow);
}

export async function refresh(selectedId) {
  const list = await schemas.listSchemas();
  $('schema').replaceChildren(...list.map((item) => new Option(`${item.schemaName} (${item.status})`, item.id)));
  if (selectedId) $('schema').value = selectedId;
  await show($('schema').value);
}

$('schema').onchange = () => show($('schema').value);
$('add').onclick = () => addRow({ name: '', dataType: 'string', required: false, hints: [] });

$('example').onclick = async () => {
  try {
    let schema = await schemas.createSchema('Delivery Notes', 'Delivery Note');
    schema = await schemas.saveFields(schema, schemas.deliveryNoteFields, true); // replaces the sample field
    schema = await schemas.saveRecognition(schema, ['Delivery Note'], 70);
    await refresh(schema.summary.id);
    say('Created.');
  } catch (error) {
    say(error.message);
  }
};

$('editor').onsubmit = async (event) => {
  event.preventDefault();
  const fields = readRows();
  const names = fields.map((field) => field.name.toLowerCase());
  if (new Set(names).size < names.length) return say('Two fields have the same name.');

  try {
    try {
      await schemas.saveFields(current, fields);
    } catch (error) {
      if (error.details?.title !== 'BreakingChange') throw error;
      if (!confirm(`${error.message}. Save anyway?`)) return;
      await schemas.saveFields(current, fields, true);
    }
    await show(current.summary.id);
    say('Saved.');
  } catch (error) {
    say(error.message);
  }
};
```

Call `refresh()` when the user opens the screen.

**Check:**

1. Click **Create "Delivery Notes"**. You see **Created.** and four fields.
2. Upload `delivery-note.pdf` in your [document screen](./documents). Its schema is **Delivery Notes** and its status is **Completed**.
3. Remove the line **Delivery Date** from the document and upload it again. Now it waits for review, because a required value is missing.

## Change a schema that is in use

- **New fields and new settings** are saved at once.
- **Removing or renaming a field, or changing its type,** needs a confirmation. The first request answers `409` with the title `BreakingChange` and lists the changes. Show them, and send the request again with `X-Confirm-Breaking-Changes: true` when the user agrees.
- **Documents that wait for review** are read again when the change affects them.

To show what will happen before the user saves, send the same body to `POST /schema-packages/{id}/schema/impact`. It saves nothing. The answer has the `changes`, the `destinations` that need an update, and in `documents.underReview` the number of waiting documents.

## Turn off or delete a schema

| Request | What happens |
|---|---|
| `GET /schema-packages/{id}/usage` | Shows how many documents use the schema now. Ask this first |
| `POST /schema-packages/{id}/disable` | The schema is not used for new documents. `/enable` turns it on again |
| `DELETE /schema-packages/{id}` | Removes your own schema from the list. `POST /schema-packages/{id}/restore` brings it back |
| `POST /schema-packages/{id}/reset` | Sets a built-in schema back to how it was delivered. Built-in schemas cannot be deleted |

## Check a schema for mistakes

Ask the server to check a saved schema, for example before you use it for real documents. Nothing is changed. Add this to `schemas.js`:

```js
export const checkSchema = (id) => api('POST', `/schema-packages/${id}/validate`);
```

The answer has `isValid`, `errors` and `warnings`. The last two are lists of messages that you can show as they are. A schema with only warnings works.

## Copy a schema

A copy is a good start when an existing schema almost fits:

```js
export const copySchema = (id, name) =>
  api('POST', `/schema-packages/${id}/duplicate`, { schemaName: name });
```

The answer is the new schema. Its ID is in `summary.id`.

**Caution:** The copy is active at once and recognises the same documents as the original. Until you change it, documents of this type wait for review, because two schemas fit equally well. Turn the copy off first with `POST /schema-packages/{id}/disable`. Then change its fields and keywords, and turn it on again.

## Export and import a schema

Use this to move a schema from a test server to your live server. The export is a `.zip` file. Add `request` to the import at the top of `schemas.js`, then add the new functions:

```js
import { api, request } from './api.js';

export async function exportSchema(id) {
  const { fileName } = await api('GET', `/schema-packages/${id}/export`);
  const response = await request('GET', `/schema-packages/${id}/export/download`);
  const address = URL.createObjectURL(await response.blob());
  const link = document.createElement('a');
  link.href = address;
  link.download = fileName;
  link.click();
  URL.revokeObjectURL(address);
}

function asForm(file) {
  const form = new FormData();
  form.append('file', file);
  return form;
}

// Checks the file. Imports nothing.
export const checkImport = (file) => api('POST', '/schema-packages/import/validate', asForm(file));

export const importSchema = (file) => api('POST', '/schema-packages/import', asForm(file));
```

`file` comes from an `<input type="file" accept=".zip">`. Import in three steps:

1. Call `checkImport` and show the answer. When `isValid` is `false`, show the `message` of each item in `errors` and stop.
2. Show `package.schemaName`, `package.fieldCount` and the texts in `conflicts`. If the name is already used, the text in `conflicts` says which new name the schema gets, for example **Delivery Notes Copy**.
3. When the user agrees, call `importSchema`. The ID of the new schema is in `package.summary.id`.

An imported schema is turned off. Check its fields, then turn it on with `POST /schema-packages/{id}/enable`.

**Check:** Export **Delivery Notes** and import the same file. The list shows a second schema named **Delivery Notes Copy** with the status `Disabled`. Delete it afterwards.

## If something goes wrong

| You see | Cause and fix |
|---|---|
| `428`, `If-Match … is required` | The request has no `If-Match` header |
| `412`, `VersionMismatch` | The schema was saved since you read it. Load it again, then repeat the change |
| `409`, `A package named … already exists` | Choose another name |
| `409`, `BreakingChange` | Ask the user, then send the request with `X-Confirm-Breaking-Changes: true` |
| `422`, `Duplicate field name: …` | Give each field its own name |
| `422`, `Confidence threshold for … must be between 50 and 100` | Use a number from 50 to 100, or leave the value out |
| `400`, **The file is not a valid package archive** | The file is not a `.zip` file from an export |
| `400`, `Unsupported field data type` | Use one of the types from Step 2, in small letters |
| `403` | The user is not a Schema Designer or Tenant Administrator, or the request deletes a built-in schema |
| All values are right, but the document still waits for review | The score is too low. Name the fields like the labels on the document, and add a keyword. See Step 3 |
| Documents wait for review after you copied a schema | The copy and the original fit equally well. Turn one of them off, or give them different fields and keywords |
| The document gets another schema | Add a keyword that is only on this type of document |

## Next steps

- [Build the review screen](./review-screen): let people check the documents that are not approved automatically.
- [Set up destinations and follow deliveries](./destinations): send approved documents to your own systems.
- [Schemas in the web app](../admin-guide/schemas): the same settings, explained for the Bold IDP web app.
