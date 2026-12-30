---
title: "Show the document and highlight fields"
description: "Show the uploaded file in your UI and mark where each value was found."
sidebar:
  badge:
    text: "New"
    variant: "success"
---

You will show the uploaded file in your page. When a person clicks a field, your page marks the place in the document where the value was found.

## Before you start

- You have the document's ID, and its status is `ReviewRequired` or `Completed`. See [Upload and track documents](./documents).
- The examples use `api` and `request` from `api.js` in [Sign-in and permissions](./sign-in#step-1-create-a-helper-for-all-requests).

## Step 1: Show the file

Every signed-in user can get the file:

```http
GET /api/v1/documents/{documentId}/file
```

An address in `<iframe src>` or `<img src>` cannot send the token, so the server answers `401`. Get the file with your helper first, then show it:

```js
import { request } from './api.js';

export async function showFile(documentId, iframe) {
  const response = await request('GET', `/documents/${documentId}/file`);
  iframe.src = URL.createObjectURL(await response.blob());
}
```

The browser shows the file with its own PDF viewer. This is enough if you do not need highlights.

**Note:** The server sends every file as a PDF, also when a person uploaded a PNG or JPG. You need only one kind of viewer. To get the original picture, add `?download=true` to the address.

## Step 2: Draw the pages yourself

To put marks on the document, your page must draw it. This example uses [PDF.js](https://mozilla.github.io/pdf.js/), a free viewer library. Put it in a file named `viewer.js`:

```js
import * as pdfjs from 'https://cdn.jsdelivr.net/npm/pdfjs-dist@6.5.438/build/pdf.min.mjs';
import { api, request } from './api.js';

pdfjs.GlobalWorkerOptions.workerSrc =
  'https://cdn.jsdelivr.net/npm/pdfjs-dist@6.5.438/build/pdf.worker.min.mjs';

export async function showDocument(documentId, container) {
  // Positions of a PDF are in points. For a picture, the page is measured in pixels
  // (96 per inch), so convert its size to points (72 per inch).
  const { contentType } = await api('GET', `/documents/${documentId}/content`);
  const toPoints = contentType === 'application/pdf' ? 1 : 72 / 96;

  const response = await request('GET', `/documents/${documentId}/file`);
  const pdf = await pdfjs.getDocument({ data: await response.arrayBuffer() }).promise;

  container.replaceChildren();
  for (let number = 1; number <= pdf.numPages; number++) {
    const pdfPage = await pdf.getPage(number);
    const size = pdfPage.getViewport({ scale: 1 });
    const viewport = pdfPage.getViewport({ scale: 2 }); // draw larger, so text is sharp

    const page = document.createElement('div');
    page.className = 'page';
    page.dataset.number = number;
    page.dataset.width = size.width * toPoints; // the page size in points
    page.dataset.height = size.height * toPoints;

    const canvas = document.createElement('canvas');
    canvas.width = viewport.width;
    canvas.height = viewport.height;
    page.append(canvas);
    container.append(page);

    await pdfPage.render({ canvas, viewport }).promise;
  }
}
```

`/documents/{documentId}/content` tells you what kind of file was uploaded. The example needs it to put marks in the right place on pictures.

Add these styles:

```css
.page { position: relative; margin-bottom: 16px; border: 1px solid #ccc; }
.page canvas { display: block; width: 100%; }
.mark { position: absolute; background: rgba(255, 200, 0, 0.35); outline: 2px solid #e09b00; }
```

**Note:** The example loads PDF.js from a public address. For real use, install it with `npm install pdfjs-dist` and serve it with your own files.

## Step 3: Mark a field

`GET /api/v1/documents/{documentId}/fields` returns the position of each value:

```json
{
  "fieldName": "InvoiceNumber",
  "fieldValue": "INV-1001",
  "confidence": 95,
  "pageNumber": 1,
  "boundingBox": { "page": 1, "x": 165.812, "y": 85.5, "width": 59.136, "height": 14 }
}
```

| Value | Meaning |
|---|---|
| `pageNumber` | The page. The first page is 1 |
| `x`, `y` | The top left corner of the value, measured from the top left corner of the page |
| `width`, `height` | The size of the value |

All four numbers are in **points**, the unit of PDF files. One inch is 72 points. A US Letter page is 612 points wide and 792 points high.

Add this function to `viewer.js`. It uses percentages, so the mark stays in place when the page gets wider or narrower:

```js
export function markField(container, field) {
  container.querySelectorAll('.mark').forEach((mark) => mark.remove());

  const box = field.boundingBox;
  const page = container.querySelector(`.page[data-number="${field.pageNumber}"]`);
  if (!box || !page) return false; // the position is not known

  const percent = (value, total) => `${(value / total) * 100}%`;
  const mark = document.createElement('div');
  mark.className = 'mark';
  mark.style.left = percent(box.x, page.dataset.width);
  mark.style.top = percent(box.y, page.dataset.height);
  mark.style.width = percent(box.width, page.dataset.width);
  mark.style.height = percent(box.height, page.dataset.height);
  page.append(mark);
  mark.scrollIntoView({ block: 'center' });
  return true;
}
```

`boundingBox` can be empty. The function then returns `false`, and you can show "Position not known".

## Step 4: Put it together

```html
<div style="display: flex; gap: 24px">
  <div id="document" style="flex: 2"></div>
  <div id="fields" style="flex: 1"></div>
</div>
```

```js
import { api } from './api.js';
import { showDocument, markField } from './viewer.js';

export async function openDocument(documentId) {
  const container = document.getElementById('document');
  const fields = await api('GET', `/documents/${documentId}/fields`);
  await showDocument(documentId, container);

  document.getElementById('fields').replaceChildren(...fields.map((field) => {
    const button = document.createElement('button');
    button.textContent = `${field.fieldName}: ${field.fieldValue} (${Math.round(field.confidence)}%)`;
    button.onclick = () => markField(container, field);
    return button;
  }));
}
```

**Check:** upload `invoice-complete.pdf` from the [sample app](./quick-start) and open it. Click **InvoiceNumber**. A yellow box appears around `INV-1001`.

## Positions in the review screen

The review workspace, `GET /api/v1/reviews/{reviewId}/workspace`, returns positions in another form. Each field has `locationMetadata` instead of `boundingBox`, and `viewer.coordinateUnit` tells you the unit:

| `viewer.coordinateUnit` | Example of `x` | Percentage from the left |
|---|---|---|
| `points` | `165.812` | `x / pageWidth * 100` |
| `normalized` | `0.274` | `x * 100` |

**Important:** Always read `coordinateUnit`. The same review screen gets `points` for an uploaded PDF and `normalized` for an uploaded picture. If you use only one of them, the marks are in the wrong place for the other files.

This function turns a review field into the form that `markField` expects:

```js
export function fromReview(field, viewer, page) {
  const place = field.locationMetadata;
  if (!place) return { ...field, boundingBox: null };
  const inPoints = viewer.coordinateUnit === 'points';
  const x = inPoints ? 1 : Number(page.dataset.width);
  const y = inPoints ? 1 : Number(page.dataset.height);
  return {
    ...field,
    boundingBox: { x: place.x * x, y: place.y * y, width: place.width * x, height: place.height * y },
  };
}
```

`page` is the page element that `showDocument` made for `field.pageNumber`.

## Confidence scales

Confidence says how sure the server is. It uses two scales:

| Where | Field | Scale |
|---|---|---|
| `/documents/{id}/fields` | `confidence` | 0 to 100 |
| Review workspace, each field | `confidence` | 0 to 100 |
| `/documents` | `extractionConfidence` | 0 to 100 |
| `/documents` | `classificationConfidence` | 0 to 1 |
| `/reviews` | `confidence` | 0 to 1 |

Multiply the 0 to 1 values by 100 before you show them.

## If something goes wrong

| You see | Cause and fix |
|---|---|
| `401` in the frame, or an empty picture | The address was used directly in `src`. Get the file with `request` first, as in Step 1 |
| `404` for the file | The document does not exist, or it was deleted |
| The mark is right on PDFs, but too far to the top left on pictures | The page size of the picture was not converted to points. See `toPoints` in Step 2 |
| The mark is wrong only in the review screen | Read `coordinateUnit`. See [Positions in the review screen](#positions-in-the-review-screen) |
| The mark moves away when the window changes size | The mark uses pixels. Use percentages, and keep `position: relative` on the page |
| The document does not appear, and the browser console names a content security policy | Your web server blocks the PDF.js address. Serve PDF.js with your own files |

## Next steps

- [Review documents through the API](../api/review-api): let a person correct and approve the values.
- [Upload and track documents](./documents)
