---
title: "Sample applications"
description: "Small apps that you can run, read and copy from."
sidebar:
  label: "Sample applications"
  badge:
    text: "New"
    variant: "success"
---

The samples are small apps on GitHub. They use only the Bold IDP server, not the Bold IDP web app. Run one to see how things work, then copy the parts you need.

All samples are in one repository: [bold-idp-samples](https://github.com/BalamuruganShanmugam/bold-idp-samples).

## Available samples

| Sample | Built with | What it shows |
|---|---|---|
| [01-quickstart](https://github.com/BalamuruganShanmugam/bold-idp-samples/tree/main/01-quickstart) | HTML and JavaScript, no framework | Sign in, upload, wait for the result, read the fields, correct and approve |

## Run a sample

[Run the sample app](./quick-start) explains every step. In short:

1. Get the files:

   ```bash
   git clone https://github.com/BalamuruganShanmugam/bold-idp-samples.git
   cd bold-idp-samples/01-quickstart
   ```

2. Copy `.env.example` to `.env` and fill it in.
3. Run `docker compose up`.
4. Open `http://localhost:3000`.

## What is in 01-quickstart

| File | What it does | Read more |
|---|---|---|
| `compose.yaml` | Starts the server and the web page | [Deploy with Docker](../admin-guide/deployment/docker) |
| `.env.example` | The settings you fill in | [Run the sample app](./quick-start#step-4-fill-in-the-settings) |
| `server.js` | Sends the page to the browser and forwards `/api` to the server | [Connect your UI](./connect-your-ui) |
| `public/index.html` | The page | |
| `public/app.js` | All calls to the server | [Upload and track documents](./documents) |
| `sample-files` | A complete invoice, and one with missing values | |

## Turn the sample into your own UI

1. Copy the folder `01-quickstart` to a new project.
2. Replace the files in `public` with your own pages. Keep `server.js`: it already forwards `/api`.
3. Add one screen at a time. Each page of this guide has code that you can copy:

| Screen | Code to copy | Files |
|---|---|---|
| Sign in, invitations, password reset | [Sign-in and permissions](./sign-in) | `api.js`, `auth.js` |
| Document list and upload | [Upload and track documents](./documents) | |
| Document with highlighted fields | [Show the document](./show-document) | `viewer.js` |
| Review | [Build the review screen](./review-screen) | `review.js` |
| Schemas | [Set up schemas](./schemas) | `schemas.js` |
| Destinations and deliveries | [Set up destinations](./destinations) | `destinations.js`, `deliveries.js` |
| Error messages next to inputs | [Handle errors](./errors) | `errors.js` |
| AI settings and secrets | [Set up AI and environment variables](./ai-and-variables) | `ai.js`, `variables.js` |
| Email and SFTP sources | [Set up email and SFTP sources](./sources) | `sources.js` |
| Dashboard and error log | [Build dashboard and monitoring screens](./dashboards) | `dashboard.js` |

All of them use `api.js`, so start with [Sign-in and permissions](./sign-in#step-1-create-a-helper-for-all-requests).

**Using React, Angular or Vue?** `api.js` and the files with only requests work without a change. Replace only the code that builds the page.

**Using another language, such as C# or Python?** Send the same requests. Open `/swagger` on the server to see each one.

**Important:** The sample is for learning. It keeps its data in memory. Before real use, work through the [Go-live checklist](./go-live).

## Report a problem

If a sample does not work, open an [issue on GitHub](https://github.com/BalamuruganShanmugam/bold-idp-samples/issues). Write what you did, what you expected and what happened. Do not include passwords, keys or real documents.

## Next steps

- [Run the sample app](./quick-start)
- [Connect your UI](./connect-your-ui)
