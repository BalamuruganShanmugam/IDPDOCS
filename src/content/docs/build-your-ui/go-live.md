---
title: "Go-live checklist"
description: "Check security, data, backups and your screens before people use your UI for real work."
sidebar:
  label: "Go-live checklist"
  badge:
    text: "New"
    variant: "success"
---

Work through this list before people use your UI for real work. Do it first on a test installation, then on the real one.

## Before you start

- Your UI works with the server on a test installation. See [Connect your UI](./connect-your-ui).
- The server runs on the test installation. See [Install the server](#install-the-server). You can change its settings and restart it, because it reads them only when it starts.
- You have a PostgreSQL or SQL Server database.

## Install the server

The server from [Connect your UI](./connect-your-ui#start-the-server-on-your-computer) is only for development on your own computer. For a test or real installation, use the existing deployment pages. They install the server **and** the Bold IDP web app, so leave out or replace the web app:

| Page | Use it for | What you do differently |
|---|---|---|
| [Deploy with Docker](../admin-guide/deployment/docker) | Any computer with Docker | **Step 1:** skip it, because you get the server image from Docker Hub. **Step 2:** use the name of that image instead of `boldidp-api`. **Step 3:** skip it, and start your own UI instead |
| [Deploy on an Azure Linux VM](../admin-guide/deployment/azure-linux-vm) | A complete example with HTTPS and a database | **Step 4:** you need only the server image. **Step 6:** under `web`, use the image of your own UI. **Step 8:** sign in with your own UI |

Your web server must reach the server container:

- **Your web server runs in Docker too:** put both containers in the same Docker network. Docker Compose does this for you.
- **Your web server runs directly on the same computer:** add `-p 127.0.0.1:8080:8080` to the `docker run` command of the server.

In the Azure example, your UI image must send its pages on port 80. The `https` container already forwards `/api` to the server, so your image does not have to.

**Check:** `/health/ready` on the server answers `Healthy` or `Degraded`, and you can sign in with your own UI.

## Step 1: Keep your data

The development server keeps its data in memory, so a restart deletes it. For real use, set these on the server container:

| Setting | Value |
|---|---|
| `Database__Provider` | `PostgreSql` or `SqlServer` |
| `Database__ConnectionString` | The connection to your database |
| `Storage__RootPath` | The folder for the document files, on a Docker volume. To use cloud storage instead, see the [Configuration reference](../admin-guide/configuration#database-and-storage) |
| `ApiIntake__DataProtectionKeysPath` | A folder on a Docker volume, for example `/var/lib/boldidp/keys` |
| `Integrations__SecretEncryptionKey` | Your secret key. Create a new one for the real installation, and keep a copy outside the server |
| `Syncfusion__LicenseKey` | Your licence key. Without it, values can contain trial text |

[Deploy with Docker](../admin-guide/deployment/docker) shows a complete command. The [Configuration reference](../admin-guide/configuration) explains every setting and its default value.

**Caution:** If you lose the secret key, every saved secret must be entered again.

**Check:** upload a document, then **remove the container and create it again**. The document is still there and you can open its file.

## Step 2: Protect the address

- [ ] People open your UI only over `https://`.
- [ ] `App__PublicUrl` is that `https://` address. Links in emails use it.
- [ ] Your web server forwards only what your UI needs: `/api`.
- [ ] Port 8080 of the server is closed to the internet. Otherwise anyone can open `/swagger` and `/health/details`.
- [ ] If your pages use another address than the server, `Cors__AllowedOrigins` lists only your own addresses.
- [ ] Your web server sends the address of the user in `X-Forwarded-For`. Without it, all users share one sign-in limit of 20 tries a minute.
- [ ] Your web server accepts uploads of 51 MB. The largest document is 50 MB.

[Connect your UI](./connect-your-ui) explains each setting.

**Check:** from a computer outside your network, `https://idp.example.com` opens your UI, and `http://idp.example.com:8080/health/live` does **not** answer. Use your own address.

## Step 3: Keep secrets out of the browser

Everything in your pages can be read by the people who open them.

- [ ] No API key is in the browser code. API keys belong in programs on a server. See [Authentication](../api/authentication).
- [ ] No password, database connection or secret key is in the browser code or in Git.
- [ ] Passwords of destinations are [environment variables](./ai-and-variables#step-1-save-a-secret-as-a-variable), such as `env:ERP_TOKEN`. A password typed directly into a destination is stored as plain text.
- [ ] Your pages load scripts only from places you trust, because a script can read the user's token.
- [ ] Your pages show values from documents as text (`textContent`), never as HTML (`innerHTML`). A document can contain HTML.

**Check:** open your UI, press F12, choose **Sources**, and search all files for `X-Api-Key` and `password`. You find no real key or password.

## Step 4: Replace the first administrator

The settings `Identity__BootstrapAdmin__Name`, `…__Email` and `…__Password` create the [first administrator](../admin-guide/configuration#first-administrator-and-email). They contain a password, so remove them:

1. Sign in as the first administrator.
2. Invite a real administrator with your own user screen or the API. See [Users and passwords](../api/users-and-passwords).
3. Sign in as the new administrator, and check that the **Users** screen opens.
4. Remove the three `Identity__BootstrapAdmin__…` settings and restart the server.
5. Disable the first administrator if nobody uses it. If you keep it, give it a new password.

**Check:** the new administrator can still sign in after the restart.

## Step 5: Set up emails

Set these on the server container, so that invitations and password resets are sent:

| Setting | Value |
|---|---|
| `Email__Host` | Your mail server, for example `smtp.office365.com` |
| `Email__Username` | The email address that signs in. The emails are also sent from it |
| `Email__Password` | Its password. Microsoft 365 and Gmail need an app password |

The server uses port 587. To change it, set `Email__Port`. See the [Configuration reference](../admin-guide/configuration#first-administrator-and-email).

**Check:** invite yourself with a second email address. The link in the email opens your page `/accept-invitation`, and you can set a password. Then try **Forgot password**. Its link opens your page `/reset-password`.

## Step 6: Run one server and watch it

- [ ] Run **one** container of the server. Two containers can import the same email or file twice.
- [ ] The container starts again by itself. In Docker Compose, use `restart: unless-stopped`.
- [ ] Use a fixed version of the image, not `latest`, so that an update never comes as a surprise.
- [ ] A monitoring tool in your network calls the server every minute:

| Address | Answer |
|---|---|
| `/health/live` | `Healthy` when the program runs |
| `/health/ready` | `Healthy` or `Degraded` with status `200` when it can work. `Degraded` is normal |
| `/health/details` | The reason for each problem, as JSON |

**Check:** stop the server for a moment. Your monitoring tool reports it, and your UI shows a clear message, not an empty page.

## Step 7: Back up, and try the restore

Back up these three together: the **database**, the **document files**, and the **keys** (your secret key and the key folder). Keep the keys in another place than the database backup. See [Backup and restore](../admin-guide/deployment/backup).

**Check:** restore a backup on a test server. Sign in and open a document.

## Step 8: Try your UI like a real user

| Try this | What must happen |
|---|---|
| Upload a clear invoice with a number, date, vendor name and total | It is approved without a person |
| Upload an invoice without a date and a vendor name | It waits in your review screen. You can fill in the values and approve it |
| Upload a Word file | A clear message. Only PDF, PNG and JPG are accepted |
| Open the same review in two browsers with two users | The second user sees who is working on it |
| Sign in as a reviewer | Menus the reviewer may not use are hidden |
| Leave the UI open for more than 8 hours, then click something | Your sign-in page opens |
| Approve a document that goes to a destination | The delivery is **Delivered** |

Use your own real documents too. If many of them wait for a person, see [Set up schemas](./schemas).

## Before every update

1. Read the release notes.
2. Back up, as in Step 7.
3. Update the test installation first, and repeat Step 8.
4. Update the real installation.

Test your own UI with every new server version, because it is not updated together with the server.

## If something goes wrong

| Problem | Cause and fix |
|---|---|
| All documents are gone after a restart | `Database__Provider` is not set, or the volume is missing. See Step 1 |
| Links in emails open `http://localhost:5173` | `App__PublicUrl` is empty |
| Saved passwords stop working after an update | The secret key changed, or the key folder is not on a volume |
| Values contain "trial version" text | `Syncfusion__LicenseKey` is missing |
| The same email is imported twice | Two servers are running. See Step 6 |

## Next steps

- [Security](../admin-guide/security): how the server protects data.
- [Build dashboard and monitoring screens](./dashboards): see problems early.
