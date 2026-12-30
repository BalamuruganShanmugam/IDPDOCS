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

The server from [Connect your UI](./connect-your-ui#start-the-server-on-your-computer) is only for development on your own computer. For a test or real installation, choose one of these pages. Both install only the server:

| Page | Use it for |
|---|---|
| [Deploy the server with Docker](../admin-guide/deployment/docker) | Any computer with Docker. You add the database and HTTPS yourself |
| [Deploy the server on an Azure Linux VM](../admin-guide/deployment/azure-linux-vm) | A complete example, with a database and HTTPS |

You do not need the pages under **Install the web app**. Your own UI takes the place of the web app.

### Connect your own UI to the installed server

After [Deploy the server with Docker](../admin-guide/deployment/docker), your web server must forward `/api` to the server container. The address depends on where your web server runs:

| Your web server runs | Forward `/api` to |
|---|---|
| In a Docker container | `http://api:8080`. Start your container with `--network boldidp`, so that it is in the same network |
| Directly on the same computer | `http://localhost:8080` |

[Connect your UI](./connect-your-ui#step-3-connect) has the nginx settings.

### Add your own UI on the Azure VM

After [Deploy the server on an Azure Linux VM](../admin-guide/deployment/azure-linux-vm), add your UI as one more container. Your image must send its pages on port 80. It does not have to forward `/api`, because the `https` container already does that.

1. Get your image onto the VM with `sudo docker pull` or `sudo docker load`.
2. Paste this block, with the name of your image. It creates a second file next to `docker-compose.yml`. Docker Compose reads both.

   ```bash
   cd ~/bold-idp
   cat << 'EOF' > docker-compose.override.yml
   services:
     web:
       image: "<your UI image>:<tag>"
       restart: unless-stopped
   EOF
   ```

3. Send all other addresses to your UI, and start it:

   ```bash
   sed -i 's/respond 404/reverse_proxy web:80/' Caddyfile
   sudo docker compose up -d
   sudo docker compose restart https
   ```

**Check:** your address opens your own UI, and you can sign in with the first administrator.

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

[Deploy the server with Docker](../admin-guide/deployment/docker#step-3-start-the-server) shows a complete command. The [Configuration reference](../admin-guide/configuration) explains every setting and its default value.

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
