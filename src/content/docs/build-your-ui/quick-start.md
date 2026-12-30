---
title: "Run the sample app"
description: "Run the Bold IDP server with a small sample page and approve your first document."
sidebar:
  badge:
    text: "New"
    variant: "success"
---

You will start the Bold IDP server and a sample web page on your computer, upload an invoice, and approve it. You do not need the Bold IDP web app, and you do not write any code.

The sample is on GitHub: [bold-idp-samples / 01-quickstart](https://github.com/BalamuruganShanmugam/bold-idp-samples/tree/main/01-quickstart). It is plain HTML and JavaScript.

## Before you start

- Install [Docker Desktop](https://docs.docker.com/get-started/get-docker/) and start it.
- Install [Git](https://git-scm.com/downloads).
- Have the name and tag of the Bold IDP server image on Docker Hub. Ask your Bold IDP contact if you do not have them.

## Step 1: Get the sample

```bash
git clone https://github.com/BalamuruganShanmugam/bold-idp-samples.git
cd bold-idp-samples/01-quickstart
```

## Step 2: Create your settings file

Copy `.env.example` to a new file named `.env`.

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

macOS or Linux:

```bash
cp .env.example .env
```

## Step 3: Create a secret key

The server uses this key to protect saved passwords. It does not start without one. Run the command and copy the text it prints.

Windows PowerShell:

```powershell
$b = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b)
```

macOS or Linux:

```bash
openssl rand -base64 32
```

## Step 4: Fill in the settings

Open `.env` in a text editor and fill in these values:

| Setting | What to enter |
|---|---|
| `BOLD_IDP_IMAGE` | The server image and its tag |
| `SECRET_KEY` | The key from Step 3 |
| `ADMIN_EMAIL` | The email you will sign in with |
| `ADMIN_PASSWORD` | A new password: at least 8 characters, with a letter and a number |
| `SYNCFUSION_LICENSE_KEY` | Optional. Without it, extracted text can contain trial messages |

**Caution:** `.env` contains secrets. Do not share it or add it to Git.

## Step 5: Start

```bash
docker compose up
```

The first start downloads the images, so it can take a few minutes.

**Check:** open `http://localhost:3000`. You see a page with the title **Bold IDP quick start** and a sign-in form.

## Step 6: Upload a clear invoice

1. Sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`.
2. Choose `invoice-complete.pdf` from the `sample-files` folder.
3. Click **Upload**.

**Check:** after a few seconds you see the extracted fields and the message **Approved automatically**. All required values were found, so nobody has to check them.

## Step 7: Review an unclear invoice

1. Choose `invoice-missing-values.pdf` and click **Upload**.
2. The fields **InvoiceDate** and **VendorName** are empty, so the server asks a person. Enter `2026-12-01` and `Contoso Ltd`.
3. Click **Approve**.

**Check:** you see **Approved. Thank you.** You have processed your first documents.

## Step 8: Stop

Press `Ctrl+C` in the terminal.

**Note:** This sample keeps its data in memory. When you stop it, the documents and users are gone. It is only for trying things out on your own computer. For real use, see [Install the server](./go-live#install-the-server).

## What the page did

The sample uses 8 requests. All addresses start with `/api/v1`. You can read the code in [`public/app.js`](https://github.com/BalamuruganShanmugam/bold-idp-samples/blob/main/01-quickstart/public/app.js).

| Step | Request | Learn more |
|---|---|---|
| Sign in | `POST /auth/login` | [Sign-in and permissions](./sign-in) |
| Upload the file | `POST /documents/upload` | [Upload files](./documents#step-1-upload-files) |
| Wait until it is read | `GET /documents/{documentId}/status` | [Update the status](./documents#step-4-update-the-status-by-itself) |
| Show the values | `GET /documents/{documentId}/fields` | [Show the extracted fields](./documents#step-5-show-the-extracted-fields) |
| Find the review | `GET /reviews?status=NeedsReview` | [Show the waiting reviews](./review-screen#step-1-show-the-waiting-reviews) |
| Open the review | `GET /reviews/{reviewId}/workspace` | [Open and lock a review](./review-screen#step-2-open-and-lock-a-review) |
| Reserve it for one person | `POST /reviews/{reviewId}/lock` | [Open and lock a review](./review-screen#step-2-open-and-lock-a-review) |
| Approve it | `POST /reviews/{reviewId}/approve` | [Save, approve and reject](./review-screen#step-4-save-approve-and-reject) |

The four review requests are used only for the unclear invoice.

## If something goes wrong

| You see | Do this |
|---|---|
| `Set BOLD_IDP_IMAGE in .env`, or the same for another setting | That setting is empty in `.env`. Fill it in and start again |
| **The Bold IDP server does not answer yet** | Wait a few seconds. If it stays, run `docker compose logs server` and read the last lines |
| **Email or password is incorrect** | Use the values from `.env`. If you changed them after the first start, run `docker compose down`, then `docker compose up` |
| Port 3000 is already in use | Stop the other program that uses port 3000 |

## Next steps

- [Connect your UI](./connect-your-ui): replace the sample page with your own.
- [Users and passwords](../api/users-and-passwords): invite more people.
