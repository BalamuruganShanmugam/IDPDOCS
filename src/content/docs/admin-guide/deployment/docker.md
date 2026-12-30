---
title: "Deploy the server with Docker"
description: "Run the Bold IDP server as a container, with a database and persistent storage."
sidebar:
  label: "With Docker"
  badge:
    text: "Updated"
    variant: "note"
---

This page installs only the **Bold IDP server**. The user interface comes after it: the Bold IDP web app or your own UI. Step 5 shows both ways.

For a complete example with HTTPS and a database, see [Deploy the server on an Azure Linux VM](./azure-linux-vm).

## Before you start

- A computer with Docker.
- A PostgreSQL or SQL Server database that the container can reach. The examples use PostgreSQL.
- Your Syncfusion licence key.
- The address that people will open, for example `https://idp.example.com`.

## Step 1: Get the server image

Use the way that matches what you received:

| You have | Run |
|---|---|
| The name of the image on Docker Hub | `docker pull <server image>:<tag>` |
| An image file | `docker load -i bold-idp-server.tar` |
| The source code | `docker build -t bold-idp-server:<tag> .` in the server repository |

**Check:** `docker images` lists the server image. Use its name and tag in Step 3.

## Step 2: Create a network and a key

The server and the user interface talk to each other over a Docker network:

```bash
docker network create boldidp
```

Create the encryption key once, and keep a copy in a safe place:

```bash
openssl rand -base64 32
```

## Step 3: Start the server

Replace each value in `<…>`, and `idp.example.com` with your own address:

```bash
docker run -d --name api --network boldidp --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -e Database__Provider=PostgreSql \
  -e "Database__ConnectionString=Host=<database server>;Database=boldidp;Username=<user>;Password=<password>" \
  -e Storage__Provider=Local \
  -e "Integrations__SecretEncryptionKey=<key>" \
  -e ApiIntake__DataProtectionKeysPath=/var/lib/boldidp/keys \
  -e "App__PublicUrl=https://idp.example.com" \
  -e "Identity__BootstrapAdmin__Name=Administrator" \
  -e "Identity__BootstrapAdmin__Email=<your email>" \
  -e "Identity__BootstrapAdmin__Password=<first password>" \
  -e "Syncfusion__LicenseKey=<Syncfusion licence key>" \
  -v boldidp-data:/var/lib/boldidp \
  -v boldidp-files:/var/lib/boldidp/files \
  <server image>:<tag>
```

`-p 127.0.0.1:8080:8080` opens the server only on this computer, not to the internet. The [Configuration reference](../configuration) explains every setting.

## Step 4: Check the server

1. This command answers `Healthy` or `Degraded`. `Degraded` is normal when the built-in review thresholds are used.

   ```bash
   curl http://localhost:8080/health/ready
   ```

2. `http://localhost:8080/health/details` must not name the licence, the database or the storage as a problem.

If nothing answers, run `docker logs api` and read the last lines.

## Step 5: Add a user interface

| You use | Continue with |
|---|---|
| The Bold IDP web app | [Deploy the web app with Docker](./web-app-docker) |
| Your own UI | [Connect your own UI to the installed server](../../build-your-ui/go-live#connect-your-own-ui-to-the-installed-server) |
| No UI, only the API | [Sign in without a UI](../../build-your-ui/sign-in#sign-in-without-a-ui) |

After the first sign-in, set a new password for the first administrator. Then create the container again without the three `Identity__BootstrapAdmin__…` settings.

**Note:** A document that was being processed when the server stopped starts again by itself 10 minutes after its last activity. Nothing has to be uploaded again.
