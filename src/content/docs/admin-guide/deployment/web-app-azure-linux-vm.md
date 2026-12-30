---
title: "Deploy the web app on an Azure Linux VM"
description: "Add the Bold IDP web app to the server on your Azure VM."
sidebar:
  label: "On an Azure Linux VM"
  badge:
    text: "New"
    variant: "success"
---

This page adds the Bold IDP **web app**, the user interface of Bold IDP, to a server that already runs on your VM.

**Do you build your own UI?** Then you do not need this page. See [Add your own UI on the Azure VM](../../build-your-ui/go-live#add-your-own-ui-on-the-azure-vm).

## Before you start

- You finished all steps of [Deploy the server on an Azure Linux VM](./azure-linux-vm).
- You have the web app image in the **same version** as the server.

Replace the values in `<…>` as on that page.

## Step 1: Get the web app image

Use the way that matches what you received.

**A name on Docker Hub:** on the VM, download the image and give it the short name that the next steps use:

```bash
sudo docker pull <web app image>:<version>
sudo docker tag <web app image>:<version> bold-idp-client:<version>
```

**An image file:** on your computer, in the folder with the file, copy it to the VM:

```bash
scp -i <private key file> bold-idp-client.tar <vm user>@<vm address>:
```

Then load it on the VM:

```bash
sudo docker load -i ~/bold-idp-client.tar
```

**Check:** `sudo docker images` lists `bold-idp-server` and `bold-idp-client` with the same **TAG**.

## Step 2: Add the web app container

On the VM, paste this block as a whole. It creates a second file next to `docker-compose.yml`. Docker Compose reads both.

```bash
cd ~/bold-idp
cat << 'EOF' > docker-compose.override.yml
services:
  web:
    image: bold-idp-client:${BOLDIDP_VERSION}
    container_name: bold-idp-client
    restart: unless-stopped
    environment:
      BOLDIDP_API_UPSTREAM: http://api:8080
      SYNCFUSION_LICENSE_KEY: ${SYNCFUSION_LICENSE_KEY}
    depends_on:
      - api
EOF
```

Now send all other addresses to the web app instead of answering `404`:

```bash
sed -i 's/respond 404/reverse_proxy web:80/' Caddyfile
```

**Check:** `grep -c "reverse_proxy web:80" Caddyfile` shows `1`, and `sudo docker compose config --quiet` shows nothing.

## Step 3: Start the web app

```bash
sudo docker compose up -d
sudo docker compose restart https
sudo docker compose ps
```

**Check:** `api`, `web` and `https` show `Up`. None shows `Restarting`.

## Step 4: Sign in and finish

1. Open `https://idp.example.com` in a browser and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`.
2. Upload a document on the **Documents** page. After processing, its status must be **Review Required** or **Completed**.
3. Set a new password: open **Administration › Users**, click **Copy Reset Link** in your own row, open the link and enter the new password.
4. On the VM, delete the lines `ADMIN_EMAIL` and `ADMIN_PASSWORD` from `~/bold-idp/.env`. Then apply the change:
   ```bash
   cd ~/bold-idp
   sudo docker compose up -d
   ```
5. If you copied an image file, delete it: `rm ~/bold-idp-client.tar`.
6. Restart the VM with `sudo reboot`. After two minutes, open the address again. Bold IDP starts by itself, and your document is still there.

**Check:** You can sign in with the new password and open the document.

If a step fails, see [Azure Linux VM](../troubleshooting#azure-linux-vm) in the troubleshooting reference.

## Next steps

- [Back up](./backup#azure-linux-vm) the database, the documents and the encryption key.
- [Update to a new version](./azure-linux-vm#update-to-a-new-version): update the server and the web app together.
- [Invite users](../administration#users-and-invitations).
