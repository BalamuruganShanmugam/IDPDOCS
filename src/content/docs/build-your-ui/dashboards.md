---
title: "Build dashboard and monitoring screens"
description: "Show how many documents arrive, how well automation works, where documents wait, and what failed."
sidebar:
  label: "Dashboard and monitoring"
  badge:
    text: "New"
    variant: "success"
---

You will build one screen that shows the most important numbers, a small chart, where documents are waiting, and the list of errors.

## Before you start

- You have `api.js` from [Sign-in and permissions](./sign-in#step-1-create-a-helper-for-all-requests).
- Every signed-in user can read the **summary** and the **pipeline**. Everything else needs `Analytics.Read`: **Schema Designer**, **Processing Supervisor** and **Tenant Administrator**. The audit log is only for the **Tenant Administrator**.
- Upload a few documents first, so that there is something to see.

## Step 1: Create the requests

Put this in a file named `dashboard.js`:

```js
import { api, request } from './api.js';

// For every signed-in user. range is '7d' or '30d'.
export const getSummary = (range = '7d') => api('GET', `/analytics/summary?range=${range}`);
export const getPipeline = () => api('GET', '/monitor/pipeline');

// These need Analytics.Read.
export const getChart = (metric, range = '7d') => api('GET', `/analytics/timeseries?metric=${metric}&range=${range}`);
export const getCorrections = (range = '30d') => api('GET', `/analytics/corrections?range=${range}&top=5`);
export const getSources = (range = '30d') => api('GET', `/analytics/sources?range=${range}`);
export const getSchemaStatus = async () => (await api('GET', '/monitor/overview')).rows;

// filters: q (text), level ('Error' or 'Warning'), schema, from, to
export const getErrors = (filters = {}, page = 1) => api('GET', `/monitor/errors?${new URLSearchParams({ ...filters, page, pageSize: 25 })}`);

export async function downloadErrors(filters = {}) {
  const response = await request('GET', `/monitor/errors?${new URLSearchParams({ ...filters, format: 'csv' })}`);
  const link = document.createElement('a');
  link.href = URL.createObjectURL(await response.blob());
  link.download = 'error-log.csv';
  link.click();
  URL.revokeObjectURL(link.href);
  return response.headers.get('X-Truncated') === 'true'; // true: only the newest 10,000 rows
}
```

`from` and `to` are times such as `2026-12-01T00:00:00Z`. Without them, you get the errors of the last 7 days.

## Step 2: Understand the numbers

`GET /analytics/summary` answers like this. Some values are left out here:

```json
{
  "range": "7d",
  "documentsToday": 3,
  "documentsYesterday": 0,
  "stpRate": 100,
  "stpRatePrevious": null,
  "waitingForReview": 1,
  "estimatedReviewMinutes": 3,
  "averageTimeToCompleteSeconds": 8.2,
  "fieldAccuracy": null
}
```

| Value | Meaning | Text for the user |
|---|---|---|
| `documentsToday` | Documents received today | Documents today |
| `stpRate` | Finished documents where nobody had to correct a value, in percent | Without corrections |
| `waitingForReview` | Documents that wait for a person now | Waiting for review |
| `estimatedReviewMinutes` | About how long these reviews will take together | Estimated review time |
| `averageTimeToCompleteSeconds` | Average time from upload to finished | Average time |
| `fieldAccuracy` | Values that reviewers did not have to correct, in percent | Correct values |
| `…Previous` | The same number for the 7 or 30 days before. Use it to show a trend | |

- **`null` means "no data yet", not zero.** Show a dash (–).
- **Percentages** go from 0 to 100.
- **A day starts at midnight UTC,** not in the time zone of the user.
- **Users with access to only some schemas** see the numbers of these schemas.

## Step 3: Read the chart values

`getChart` returns one point for each day, also for days without documents:

```json
{ "metric": "documents", "range": "7d", "interval": "day", "points": [{ "bucket": "2026-12-30T00:00:00+00:00", "value": 3 }] }
```

| `metric` | Shows |
|---|---|
| `documents` | Documents received |
| `stp` | Percent without corrections |
| `throughput` | Documents processed |
| `queue` | Documents waiting to be processed |
| `duration` | Average processing time in seconds |

`range` can also be `6h` here. You then get one point for each hour.

**Note:** In `stp`, a day without documents has the value `0`, not `null`. Compare it with `documents` before you show it as a bad day.

## Step 4: Build the screen

```html
<p id="message"></p>
<select id="range">
  <option value="7d">Last 7 days</option>
  <option value="30d">Last 30 days</option>
</select>
<ul id="cards"></ul>

<h2>Where documents are now</h2>
<ul id="pipeline"></ul>

<section id="details" hidden>
  <h2>Documents for each day</h2>
  <table><tbody id="chart"></tbody></table>

  <h2>Most corrected fields</h2>
  <ul id="corrections"></ul>

  <h2>Errors</h2>
  <form id="filter">
    <input id="search" placeholder="Search">
    <button>Search</button>
    <button id="download" type="button">Download</button>
  </form>
  <table>
    <thead><tr><th>Time</th><th>Document</th><th>Step</th><th>Problem</th></tr></thead>
    <tbody id="errors"></tbody>
  </table>
</section>
```

```js
import * as data from './dashboard.js';
import { can } from './auth.js';

const $ = (id) => document.getElementById(id);
const say = (text) => { $('message').textContent = text; };
const show = (value, unit = '') => (value === null ? '–' : `${value}${unit}`);

async function run(action) {
  try {
    await action();
  } catch (error) {
    say(error.message);
  }
}

function showList(id, texts) {
  $(id).replaceChildren(...texts.map((text) => {
    const line = document.createElement('li');
    line.textContent = text;
    return line;
  }));
}

async function showNumbers() {
  const summary = await data.getSummary($('range').value);
  showList('cards', [
    `Documents today: ${summary.documentsToday}`,
    `Waiting for review: ${summary.waitingForReview} (about ${summary.estimatedReviewMinutes} min)`,
    `Without corrections: ${show(summary.stpRate, '%')}`,
    `Average time: ${show(summary.averageTimeToCompleteSeconds, ' s')}`,
  ]);
  showList('pipeline', (await data.getPipeline()).map((item) => `${item.stage}: ${item.count}`));
}

async function showDetails() {
  const { points } = await data.getChart('documents', $('range').value);
  const highest = Math.max(1, ...points.map((point) => point.value));
  $('chart').replaceChildren(...points.map((point) => {
    const row = document.createElement('tr');
    row.insertCell().textContent = point.bucket.slice(0, 10);
    const bar = document.createElement('meter');
    bar.max = highest;
    bar.value = point.value;
    row.insertCell().append(bar);
    row.insertCell().textContent = point.value;
    return row;
  }));

  const fields = await data.getCorrections($('range').value);
  showList('corrections', fields.map((field) => `${field.displayName}: ${field.correctedCount} times (${show(field.share, '%')})`));
  await showErrors();
}

const filters = () => ($('search').value.trim() ? { q: $('search').value.trim() } : {});

async function showErrors() {
  const { items } = await data.getErrors(filters());
  $('errors').replaceChildren(...items.map((item) => {
    const row = document.createElement('tr');
    const values = [new Date(item.date).toLocaleString(), item.transactionName, item.step, item.description];
    for (const value of values) row.insertCell().textContent = value;
    return row;
  }));
}

export async function refresh() {
  await showNumbers();
  $('details').hidden = !can('Analytics.Read');
  if (can('Analytics.Read')) await showDetails();
}

$('range').onchange = () => run(refresh);
$('filter').onsubmit = (event) => {
  event.preventDefault();
  run(showErrors);
};
$('download').onclick = () => run(async () => {
  const cut = await data.downloadErrors(filters());
  say(cut ? 'The file has only the newest 10,000 rows.' : 'Downloaded.');
});

run(refresh);
setInterval(() => { if (!document.hidden) run(showNumbers); }, 30000);
```

The last line updates the numbers every 30 seconds while the page is visible. There is no live connection to the server.

**Check:**

1. Upload `invoice-complete.pdf` and `invoice-missing-values.pdf` from the sample files, and wait about 10 seconds. **Documents today** goes up by 2, and **Waiting for review** by 1.
2. Under **Where documents are now**, **Review** also went up by 1.
3. Click **Download**. You get `error-log.csv`.
4. Sign in as a **Document Processor**. The numbers are shown, but the chart and the errors are hidden.

## Step 5: Show the status of each schema

`getSchemaStatus` returns one row for each schema, and one for finding the document type:

| Value | Meaning |
|---|---|
| `schemaName` | The schema |
| `queue` | Documents of this schema that wait to be processed |
| `throughputPerHour` | Documents processed in the last hour |
| `stpRate`, `accuracy` | Percent, or `null` without data |
| `health` | `Healthy` or `Stuck`. `Stuck` means that at least 100 documents wait and none was finished in 10 minutes |

To see how well a schema reads your documents, use `GET /monitor/schema-health`. Its `label` is `Healthy` (80% of the values were correct, or more), `NeedsAttention` (50% to 80%), `Unhealthy` (below 50%), or `InsufficientData` (fewer than 5 reviewed documents).

## Step 6: Show the audit log

The audit log shows who signed in, and who changed users, schemas or AI settings. Only a Tenant Administrator can read it:

```js
const { items, total } = await api('GET', '/admin/audit-logs?category=Security&page=1&pageSize=50');
```

- `category` is `User`, `Security`, `Schema`, `Permission` or `Document`. Leave it out to see everything.
- `pageSize` is 100 at most.
- Each entry has `occurredOn`, `actorName`, `action`, `targetName` and `details`, for example *Administrator*, *Login Success*.

## If something goes wrong

| Problem | Cause and fix |
|---|---|
| The error list shows **OCR Failed: The PDF has a text layer…** for good documents | This is not a problem. The PDF already contains text, so the server read it directly. You can hide these rows |
| `403` | The user has no `Analytics.Read`. Show only the summary and the pipeline |
| `422` with **range … is not supported** | Use `7d` or `30d`. Only the chart also accepts `6h` |
| All percentages are empty | No document was finished or reviewed in this period |
| Numbers change at an unexpected hour | A day starts at midnight UTC |

**Important:** `GET /dashboard` also appears in Swagger. The Bold IDP web app does not use it. Use the requests on this page.

## Next steps

- [Go-live checklist](./go-live): get ready for real work.
- [Set up schemas](./schemas): correct the fields that people change most.
