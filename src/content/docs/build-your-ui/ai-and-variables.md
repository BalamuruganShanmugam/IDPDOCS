---
title: "Set up AI and environment variables"
description: "Save secrets safely, connect an AI service, and see how much it is used."
sidebar:
  label: "AI and environment variables"
  badge:
    text: "New"
    variant: "success"
---

You will build a screen where an administrator saves a secret, connects an AI service and turns it on.

## Before you start

- For **environment variables**, the user is a **Schema Designer** or a **Tenant Administrator** (`Integrations.Read` to see the list, `Integrations.Manage` to change it).
- For **AI**, the user is a **Tenant Administrator** (`Admin.Ai.Manage`).
- You have `api.js` from [Sign-in and permissions](./sign-in#step-1-create-a-helper-for-all-requests).
- You have an account and a key from an AI service, or your own Ollama server.

## How it works

- **Environment variables** are secrets that the server stores encrypted. You give each one a name, such as `OPENAI_KEY`, and write `env:OPENAI_KEY` where the secret is needed. These are not the settings of the Docker container.
- **AI** is optional and off by default. The server reads documents with its own rules. When AI is on, it asks the AI service only when the rules are unsure. A document with a value from AI always goes to a person.

**Caution:** With AI on, text from documents is sent to the AI service. Check that your organisation allows this.

## Step 1: Save a secret as a variable

Put this in a file named `variables.js`:

```js
import { api } from './api.js';

const PATH = '/integrations/environment-variables';

export const listVariables = () => api('GET', PATH);

// Creates the variable. If the name exists, this replaces its value.
export const saveVariable = (name, value, description) => api('POST', PATH, { name, value, description });

export const deleteVariable = (id) => api('DELETE', `${PATH}/${id}`);
```

- **Name:** capital letters, digits and `_`, starting with a letter, for example `OPENAI_KEY`.
- **Value:** the server never returns it. The list has only names, descriptions and dates.
- **To change only the description,** send `PUT /integrations/environment-variables/{id}` with `{ "description": "…" }`.

You can use `env:NAME` for the API key of AI, for secrets of [destinations](./destinations), and for passwords of [email and SFTP sources](./sources).

**Note:** The server refuses to delete a variable that is still used by a destination, a source or the AI settings. The answer is `409`, and `referencedBy` lists where it is used. Choose another secret there first.

## Step 2: Read and save the AI settings

Put this in a file named `ai.js`:

```js
import { api } from './api.js';

export const getAiSettings = () => api('GET', '/ai/settings');

export const testAi = (settings) => api('POST', '/ai/settings/test', settings);

export const saveAiSettings = (settings) => api('PUT', '/ai/settings', settings);

// Usage per day. Without dates, you get the last 30 days.
export const getAiUsage = () => api('GET', '/ai/usage');
```

These are the values you send:

| Value | What it is |
|---|---|
| `enabled` | `true` turns AI on |
| `provider` | The AI service. See the next table |
| `model` | The name of the model, exactly as the service writes it |
| `apiKey` | The key, or `env:NAME`. Leave it out to keep the saved key |
| `clearApiKey` | `true` removes the saved key |
| `baseUrl` | The address, only for services where you can change it |
| `deploymentName` | Only for Azure OpenAI |
| `masking` | `On` replaces emails, phone, card and bank account numbers before text is sent. It does **not** hide names, postal addresses or dates of birth |

`GET /ai/settings` returns the services in `providers`, so your form can show the right inputs:

| `provider` | Needs a key | Needs an address | Needs a deployment |
|---|---|---|---|
| `AzureOpenAI` | Yes | Yes | Yes. `model` is then optional |
| `OpenAI` | Yes | No | No |
| `Gemini` | Yes | No | No |
| `Anthropic` | Yes | No | No |
| `Ollama` | No | Yes | No |
| `FoundryLocal` | No | Yes | No |

**Note:** The saved key is never returned. `hasApiKey` says whether there is one.

## Step 3: Test, then turn on

The server turns AI on only after a test with **the same** values passed. When you change the service, address, deployment, model or key, test again.

The test answers `200` also when the connection failed. Read `success`:

```json
{ "success": false, "message": "Could not reach the AI service. Check the server URL." }
```

Wrong or missing values answer `400`, with the input in `errors`:

```json
{
  "title": "AiSettingsInvalid",
  "status": 400,
  "detail": "Enter the model name.",
  "errors": [
    { "field": "model", "message": "Enter the model name." },
    { "field": "apiKey", "message": "Enter an API key." }
  ]
}
```

## Step 4: Build the screen

```html
<p id="message"></p>

<h2>Secrets</h2>
<form id="variable">
  <input id="variable-name" placeholder="NAME" required>
  <input id="variable-value" type="password" placeholder="Value" autocomplete="off" required>
  <button>Save secret</button>
</form>
<ul id="variables"></ul>

<h2>AI</h2>
<form id="ai">
  <label><input id="enabled" type="checkbox"> Use AI when the rules are unsure</label>
  <select id="provider"></select>
  <input id="baseUrl" placeholder="Server address">
  <input id="deploymentName" placeholder="Deployment name">
  <input id="model" placeholder="Model">
  <input id="apiKey" type="password" placeholder="API key or env:NAME" autocomplete="off">
  <label><input id="masking" type="checkbox"> Hide personal data</label>
  <button id="test" type="button">Test connection</button>
  <button>Save</button>
</form>
<table>
  <thead><tr><th>Day</th><th>Service</th><th>Model</th><th>Calls</th><th>Failed</th></tr></thead>
  <tbody id="usage"></tbody>
</table>
```

```js
import { listVariables, saveVariable, deleteVariable } from './variables.js';
import { getAiSettings, testAi, saveAiSettings, getAiUsage } from './ai.js';

const $ = (id) => document.getElementById(id);
const say = (text) => { $('message').textContent = text; };
let providers = [];

async function run(action) {
  try {
    await action();
  } catch (error) {
    say(error.message);
  }
}

async function showVariables() {
  const list = await listVariables();
  $('variables').replaceChildren(...list.map((item) => {
    const row = document.createElement('li');
    const remove = document.createElement('button');
    remove.type = 'button';
    remove.textContent = 'Delete';
    remove.onclick = () => run(async () => {
      if (!confirm(`Delete ${item.name}?`)) return;
      await deleteVariable(item.id);
      await showVariables();
    });
    row.append(`env:${item.name} `, remove);
    return row;
  }));
}

// Shows only the inputs that the chosen service needs.
function showInputs() {
  const chosen = providers.find((item) => item.id === $('provider').value);
  $('baseUrl').hidden = !chosen.baseUrlEditable;
  $('deploymentName').hidden = !chosen.requiresDeployment;
  $('apiKey').hidden = !chosen.requiresApiKey;
}

async function showAi() {
  const settings = await getAiSettings();
  providers = settings.providers;
  $('provider').replaceChildren(...providers.map((item) => new Option(item.name, item.id)));
  $('provider').value = settings.provider;
  for (const name of ['baseUrl', 'deploymentName', 'model']) $(name).value = settings[name];
  $('enabled').checked = settings.enabled;
  $('masking').checked = settings.masking === 'On';
  $('apiKey').value = '';
  $('apiKey').placeholder = settings.hasApiKey ? 'A key is saved. Type to replace it' : 'API key or env:NAME';
  showInputs();

  const usage = await getAiUsage();
  $('usage').replaceChildren(...usage.map((day) => {
    const row = document.createElement('tr');
    for (const value of [day.day, day.provider, day.model, day.calls, day.failures]) row.insertCell().textContent = value;
    return row;
  }));
}

const readForm = () => ({
  enabled: $('enabled').checked,
  provider: $('provider').value,
  baseUrl: $('baseUrl').value.trim(),
  deploymentName: $('deploymentName').value.trim(),
  model: $('model').value.trim(),
  apiKey: $('apiKey').value || null, // null keeps the saved key
  masking: $('masking').checked ? 'On' : 'Off',
});

export async function refresh() {
  await showVariables();
  await showAi();
}

$('provider').onchange = () => {
  $('baseUrl').value = providers.find((item) => item.id === $('provider').value).defaultBaseUrl;
  showInputs();
};
$('test').onclick = () => run(async () => say((await testAi(readForm())).message));
$('ai').onsubmit = (event) => {
  event.preventDefault();
  run(async () => {
    await saveAiSettings(readForm());
    await showAi();
    say('Saved.');
  });
};
$('variable').onsubmit = (event) => {
  event.preventDefault();
  run(async () => {
    await saveVariable($('variable-name').value.trim(), $('variable-value').value);
    $('variable').reset();
    await showVariables();
    say('Saved.');
  });
};
```

Call `refresh()` when the user opens the screen.

**Check:**

1. Save a secret with the name `OPENAI_KEY` and your key. The list shows `env:OPENAI_KEY`, without the key.
2. Tick **Use AI**, choose your service, enter the model and `env:OPENAI_KEY`, and click **Save** without a test. You see **Test the connection before turning AI on.**
3. Click **Test connection**. You see **Connected to …**
4. Click **Save**. You see **Saved.**

## Use Ollama on your own computer

The server runs in a container, so `http://localhost:11434` means the container itself, not your computer. With Docker Desktop, use `http://host.docker.internal:11434`.

## Leave a document type out of AI

You can turn AI off for one schema, for example for identity cards. See [Classification settings](../admin-guide/schemas#classification-settings).

## If something goes wrong

| Message or problem | Cause and fix |
|---|---|
| **Test the connection before turning AI on.** | A value changed after the last test. Test again, then save |
| **The provider or server URL changed. Enter the API key again.** | A saved key is never sent to another address. Enter it again |
| **Environment variable … was not found.** | The name after `env:` is wrong, or the variable was deleted |
| **Could not reach the AI service.** | Check the address, and that the server container can reach it |
| **Name must be upper case letters, digits and underscores…** | Use a name such as `OPENAI_KEY` |
| AI is on, but the usage table is empty | AI is used only when the rules are unsure. Connection tests are not counted |
| `403` | Only a Tenant Administrator may change AI settings |

## Next steps

- [Set up email and SFTP sources](./sources)
- [Set up schemas](./schemas)
