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

- A running Bold IDP server. The [Quick start](./quick-start) gives you one, or see [Deploy with Docker](../admin-guide/deployment/docker).
- If you use the server from the Quick start, open its port to your computer. In the sample's `compose.yaml`, add the last two lines under `server`, then run `docker compose up` again:

  ```yaml
  services:
    server:
      image: ${BOLD_IDP_IMAGE:?Set BOLD_IDP_IMAGE in .env}
      ports:
        - "127.0.0.1:8080:8080"
  ```

- The address people will use to open your UI, for example `https://documents.example.com`.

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

In the Quick start sample, this setting is in `compose.yaml`. Restart the server after you change it.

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

**Without nginx or Vite:** the sample contains a small Node.js web server that does the same. See [`server.js`](https://github.com/BalamuruganShanmugam/bold-idp-samples/blob/main/01-quickstart/server.js).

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

Write each address without a path and without a `/` at the end. A wildcard (`*`) is not accepted.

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

Read `token` from the address and send it with the new password. [Users and passwords](../api/users-and-passwords) shows both requests.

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
- [Users and passwords through the API](../api/users-and-passwords)
- [Review documents through the API](../api/review-api)
- [Security](../admin-guide/security)
