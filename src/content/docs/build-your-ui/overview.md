---
title: "Build your own UI"
description: "Run only the Bold IDP server and connect your own user interface to it."
sidebar:
  label: "Overview"
  badge:
    text: "New"
    variant: "success"
---

You can run the Bold IDP **server** without the Bold IDP web app, and build your own screens in any language or framework. The server reads the documents. Your UI talks to it through its API.

**New here?** [Run the sample app](./quick-start) first, so you can see everything work before you write code.

## How it fits together

```text
Browser  →  Your web server  →  Bold IDP server
            your pages          reads documents
            forwards /api       stores data
```

Your web server sends your pages to the browser and forwards every request that starts with `/api` to the Bold IDP server. The browser then sees one address. [Connect your UI](./connect-your-ui) shows how to set this up.

## Who does what

| The Bold IDP server does | You build and maintain |
|---|---|
| Stores documents and users | The pages people see |
| Reads documents and finds the document type | Your web server or hosting |
| Extracts fields and checks them against your rules | The HTTPS address people open |
| Approves clear documents, sends the others to a person | The screen where a person checks a document |
| Delivers approved data to your systems | |

## How a document moves through

| Step | What happens | Main request |
|---|---|---|
| 1. Sign in | A user signs in and your UI gets a token | `POST /api/v1/auth/login` |
| 2. Upload | Your UI sends the file | `POST /api/v1/documents/upload` |
| 3. Wait | The server reads the document in the background | `GET /api/v1/documents/{id}/status` |
| 4. Review | A person checks the values, only when needed | `/api/v1/reviews/…` |
| 5. Use the data | Your UI shows or downloads the approved data | `GET /api/v1/documents/{id}/export/json` |

### When is a document approved automatically?

When all of these are true:

- every required field has a value;
- the confidence of those fields reaches the threshold: 85%, unless the schema sets another value;
- number fields hold numbers and date fields hold dates;
- no validation rule with the severity Error fails;
- the server is sure about the document type;
- no value was filled in by AI.

Otherwise the document waits for a person, with the status `ReviewRequired`.

## Which screens to build first

Start with these four. They are enough to process documents.

| Screen | Purpose |
|---|---|
| Sign in | Get a token |
| Upload | Send a PDF, PNG or JPG file |
| Document list | Show each document and its status |
| Review | Check, correct, and approve or reject |

You also need two small pages for the links in emails: `/accept-invitation` and `/reset-password`. See [Connect your UI](./connect-your-ui#step-4-add-the-two-pages-that-emails-link-to).

A new server already has 8 schemas, including Invoice, so you do not have to create one before your first document.

## What your UI can use

Your UI can use every operation that the Bold IDP web app uses. To browse them, open `/swagger` on the server, for example `http://localhost:8080/swagger`. The sample app keeps this port closed. [Connect your UI](./connect-your-ui#before-you-start) shows how to open it.

To create your own document types, see [Set up schemas](./schemas). To send approved documents to your own systems, see [Set up destinations and follow deliveries](./destinations). To fetch documents from a mailbox or an SFTP server, see [Set up email and SFTP sources](./sources).

**Important:** These operations also appear in Swagger, but they return sample data and are not supported. Do not use them.

| Not supported | Use instead |
|---|---|
| `/api/v1/review/queue`, `/review/workbench`, `/review/approvals` | `/api/v1/reviews` |
| `/api/v1/processing/ocr`, `/processing/extraction`, `/processing/stages` | `/api/v1/documents/{id}/status` and `/documents/{id}/fields` |
| `/api/v1/tenants/…` | `/api/v1/auth/session` |
| `/api/v1/admin/summary`, `/admin/health` | `/health/ready` |

## Next steps

1. [Run the sample app](./quick-start): see the server work.
2. [Connect your UI](./connect-your-ui): use your own pages and address.
3. [Sign-in and permissions](./sign-in): let people sign in.
4. [Upload and track documents](./documents): build the document screens.
5. [Show the document and highlight fields](./show-document): let people compare the values with the file.
6. [Build the review screen](./review-screen): let people correct, approve and reject.
7. [Users and passwords](../api/users-and-passwords): invite people and give them roles.
8. [Build dashboard and monitoring screens](./dashboards): see how many documents wait and what failed.
9. [Go-live checklist](./go-live): get ready for real work.

To copy from working code, see [Sample applications](./samples).
