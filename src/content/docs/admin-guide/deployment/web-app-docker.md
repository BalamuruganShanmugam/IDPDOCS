---
title: "Deploy the web app with Docker"
description: "Run the Bold IDP web app as a container and connect it to the server."
sidebar:
  label: "With Docker"
  badge:
    text: "New"
    variant: "success"
---

The **web app** is the user interface of Bold IDP. Its container serves the pages (nginx, port 80) and forwards `/api` and `/health` to the server.

**Do you build your own UI?** Then you do not need this page. See [Install the server](../../build-your-ui/go-live#install-the-server).

## Before you start

- The server runs in the Docker network `boldidp`. See [Deploy the server with Docker](./docker).
- You have your Syncfusion licence key.

## Step 1: Get the web app image

| You have | Run |
|---|---|
| The name of the image on Docker Hub | `docker pull <web app image>:<tag>` |
| An image file | `docker load -i bold-idp-client.tar` |
| The source code | `docker build -t bold-idp-client:<tag> .` in the client repository |

Use the same version as the server.

## Step 2: Start the web app

```bash
docker run -d --name web --network boldidp --restart unless-stopped \
  -p 80:80 \
  -e BOLDIDP_API_UPSTREAM=http://api:8080 \
  -e "SYNCFUSION_LICENSE_KEY=<Syncfusion licence key>" \
  <web app image>:<tag>
```

`BOLDIDP_API_UPSTREAM` is the address of the server container. `api` is its name in the Docker network.

Put your HTTPS endpoint in front of the web app.

## Step 3: Check and sign in

1. Open `https://idp.example.com/health/ready`. It must answer `Healthy` or `Degraded`. The web app reaches the server.
2. Open `https://idp.example.com` and sign in with the first administrator.
3. Set a new password with **Copy Reset Link** in your own row under **Administration › Users**.
4. Create the server container again without the three `Identity__BootstrapAdmin__…` settings.

## If something goes wrong

| You see | Cause and fix |
|---|---|
| The `web` container stops, and its log says `host not found in upstream "api"` | The server is not running, or is in another network. Start it in the network `boldidp`, then run `docker start web` |
| `502` right after the start | The server is still starting. Wait a minute and try again |
