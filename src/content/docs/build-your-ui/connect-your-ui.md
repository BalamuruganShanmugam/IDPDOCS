---
title: "Connect your UI"
description: "Connect your own pages to the Bold IDP server, during development and in production."
sidebar:
  badge:
    text: "New"
    variant: "success"
---

You will connect your own web pages to the Bold IDP server. When you finish, a page on your address can sign in and call the API.

## Before you start

- A running Bold IDP server. To run one for development, follow [Start the server on your computer](#start-the-server-on-your-computer). For a test or real installation, see [Install the server](./go-live#install-the-server).
- The address people will use to open your UI, for example `https://documents.example.com`.

## Start the server on your computer

Skip this part if you already have a running server.

You need [Docker Desktop](https://docs.docker.com/get-started/get-docker/), and the name and tag of the Bold IDP server image on Docker Hub. Ask your Bold IDP contact if you do not have them.

1. Create a secret key. The server uses it to protect saved passwords and does not start without one. Run the command and copy the text it prints.

   Windows PowerShell:

   ```powershell
   $b = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b)
   ```

   macOS or Linux:

   ```bash
   openssl rand -base64 32
   ```

2. In a new folder, save this as `compose.yaml`. Replace each value in `<…>`:

   ```yaml
   services:
     server:
       image: "<server image>:<tag>"
       ports:
         - "127.0.0.1:8080:8080"
       environment:
         Database__Provider: InMemory
         Integrations__SecretEncryptionKey: "<your secret key>"
         App__PublicUrl: http://localhost:5173
         Identity__BootstrapAdmin__Name: Administrator
         Identity__BootstrapAdmin__Email: "<your email>"
         Identity__BootstrapAdmin__Password: "<a new password>"
         Syncfusion__LicenseKey: ""
   ```

   What each line means:

   | Line | What it does |
   |---|---|
   | `image` | The Bold IDP server image and its tag |
   | `ports` | Opens the server at `http://localhost:8080`, only on your computer |
   | `Database__Provider` | Where data is stored. `InMemory` needs no database, but loses everything on a restart. See [Database and storage](../admin-guide/configuration#database-and-storage) |
   | `Integrations__SecretEncryptionKey` | The secret key from step 1. See [Keys and licence](../admin-guide/configuration#keys-and-licence) |
   | `App__PublicUrl` | The address of **your UI**. `http://localhost:5173` is the usual address of a Vite development server. See [Step 2](#step-2-tell-the-server-your-address) |
   | `Identity__BootstrapAdmin__Name`, `…__Email`, `…__Password` | The first administrator, created when the server starts. The password needs at least 8 characters, with a letter and a number. Do not use `$` in it, because Docker Compose reads that as a variable. See [First administrator and email](../admin-guide/configuration#first-administrator-and-email) |
   | `Syncfusion__LicenseKey` | Optional. Your licence key. Without it, extracted text can contain trial messages. See [Keys and licence](../admin-guide/configuration#keys-and-licence) |

   For every other setting, see the [Configuration reference](../admin-guide/configuration). It writes names with `:`, such as `Database:Provider`. In `compose.yaml`, write `__` (two underscores) instead: `Database__Provider`.

3. In that folder, start the server:

   ```bash
   docker compose up -d
   ```

**Check:** open `http://localhost:8080/health/ready`. It shows `Healthy` or `Degraded`. Both are fine. The first start can take a few minutes. If nothing answers, run `docker compose logs server` and read the last lines.

You can sign in with the email and password from `compose.yaml`.

**Caution:** `compose.yaml` contains secrets. Do not share it or add it to Git.

**Note:** This server keeps its data in memory. When the container is stopped or restarted, the documents and users are gone. Use it only for development.

## Step 1: Choose how the browser reaches the server

| | A. One address (recommended) | B. Two addresses |
|---|---|---|
| How | Your web server forwards `/api` to the Bold IDP server | The browser calls the Bold IDP server directly |
| Example | `https://documents.example.com/api/…` | `https://idp-api.example.com/api/…` |
| Server open to the internet | Not needed | Needed |
| Microsoft or Google mailbox sign-in | Works | Needs `/api` forwarded as well |
| Addresses shown for API sources | Correct | Need `/api` forwarded as well |

Choose **A** unless your hosting cannot forward requests.

## Step 2: Tell the server your address

Set `App__PublicUrl` to the address of **your UI**, not the address of the Bold IDP server:

```text
App__PublicUrl=https://documents.example.com
```

During development, use the address of your development server, for example `http://localhost:5173`.

The server uses this address for:

- the links in invitation and password reset emails;
- the website that may call it from a browser;
- the addresses it shows for API sources, and the return address for mailbox sign-in.

If you started the server with `compose.yaml`, change the setting there and run `docker compose up -d` again. Otherwise, restart the server after you change it.

## Step 3: Connect

### Option A: One address

**During development with Vite** (React, Vue, Svelte and others), add this to `vite.config.js`:

```js
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    proxy: {
      '/api': 'http://localhost:8080',
    },
  },
});
```

Change `http://localhost:8080` if your Bold IDP server has another address. If your config file already exists, add only the `server` part.

**In production with nginx**, use this server block. It sends your pages and forwards `/api`:

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    # Uploads can be up to 50 MB. nginx allows only 1 MB unless you set this.
    client_max_body_size 100m;

    location /api/ {
        proxy_pass http://server:8080;
        proxy_http_version 1.1;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;
    }

    # For single-page apps: open index.html for every page address.
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Replace `server:8080` with the address of your Bold IDP server.

**Important:** Keep the `X-Forwarded-For` line. The server limits sign-in attempts for each address. Without this line, all your users count as one.

In your code, call the API without a host name:

```js
const response = await fetch('/api/v1/auth/session', {
  headers: { Authorization: `Bearer ${token}` },
});
```

### Option B: Two addresses

A browser blocks calls to another address unless that server allows them. This is called CORS. The Bold IDP server allows the address in `App__PublicUrl`.

To allow more addresses, for example your development computer, add them to the server settings:

```text
Cors__AllowedOrigins__0=http://localhost:5173
Cors__AllowedOrigins__1=https://test.example.com
```

`__0` is the first address in the list and `__1` the second. Write each address without a path and without a `/` at the end. A wildcard (`*`) is not accepted. See [Web app address](../admin-guide/configuration#web-app-address).

In your code, use the full address of the server:

```js
const response = await fetch('https://idp-api.example.com/api/v1/auth/session', {
  headers: { Authorization: `Bearer ${token}` },
});
```

Do not add `credentials: 'include'`. The server uses the token, not cookies, and the browser would block the call.

## Step 4: Add the two pages that emails link to

Invitation and password reset emails open these addresses in your UI. Add a page for each:

| Address | What the page does | Request |
|---|---|---|
| `/accept-invitation?token=…` | Asks a new user to choose a password | `POST /api/v1/auth/invitations/accept` |
| `/reset-password?token=…` | Asks for a new password | `POST /api/v1/auth/reset-password` |

Read `token` from the address and send it with the new password. [Sign-in and permissions](./sign-in#step-5-add-the-invitation-page) has the code for both pages.

## Step 5: Use HTTPS in production

People send passwords and documents through your UI, so open it only over HTTPS. Set up the certificate on your web server or load balancer, and use the `https://` address in `App__PublicUrl`.

With option A, do not open port 8080 of the Bold IDP server to the internet. Only your web server needs to reach it.

## Step 6: Check

1. Open your UI, then open the browser's developer tools (F12) and choose **Console**.
2. Paste this and press Enter. With option B, put the server's address before `/api`.

   ```js
   (await fetch('/api/v1/auth/session')).status
   ```

3. Read the number:

| Result | Meaning |
|---|---|
| `401` | **Connected.** The server answered and asks you to sign in |
| `200` | Your web server answered with your own page. `/api` is not forwarded |
| `404` | Your web server does not forward `/api` |
| `502` or `504` | `/api` is forwarded, but the Bold IDP server does not answer. Check its address, and that it is running |
| `Failed to fetch`, with a CORS message | Option B: this address is not allowed. Check Step 2 and Option B |

## If something goes wrong

| Problem | Cause and fix |
|---|---|
| Large uploads fail with `413` | Your web server limits the size. Set `client_max_body_size` in nginx |
| Email links open `http://localhost:5173` | `App__PublicUrl` is empty. Set it and restart the server |
| Sign-in fails with `429` for many people at once | Too many attempts from one address. Check the `X-Forwarded-For` line |
| Every request fails with `401` after some hours | The token is valid for 8 hours. Send the user to your sign-in page |

## Next steps

- [Sign-in and permissions in your UI](./sign-in)
- [Upload and track documents](./documents)
- [Security](../admin-guide/security)
