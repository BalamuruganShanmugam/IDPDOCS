---
title: "Deploy the server on an Azure Linux VM"
description: "Install the Bold IDP server on an Ubuntu VM in Azure with Docker Compose, HTTPS and Azure Database for PostgreSQL."
sidebar:
  label: "On an Azure Linux VM"
  badge:
    text: "New"
    variant: "note"
---

This page takes you from an empty Azure subscription to a working Bold IDP **server** with HTTPS. The user interface comes after it: the Bold IDP web app or your own UI. [Add a user interface](#add-a-user-interface) shows both ways.

Do the steps in order. Each step ends with a **Check**: continue only when it gives the result shown. If it does not, see [Azure Linux VM](../troubleshooting#azure-linux-vm) in the troubleshooting reference.

One Ubuntu VM runs two containers. The data is in Azure Database for PostgreSQL.

| Container | What it does | Reachable from |
|---|---|---|
| `https` | Gets the certificate and receives all traffic | The internet, ports 80 and 443 |
| `api` | The Bold IDP server | Inside the VM only |

## What you need

- An Azure subscription where you can create a VM and a database.
- From your Bold IDP supplier: the server image, its version number, and your Syncfusion licence key.
- A DNS name that you can manage, such as `idp.example.com`.
- A computer with `ssh` and `scp`. Windows 10 and 11, macOS and Linux include them.
- Outgoing internet access from the VM, to install Docker and get the certificate. Azure allows it unless your company blocks it. For the other addresses that Bold IDP uses, see [Network](./prerequisites#network).

Write these values down as you go. Replace them wherever a command shows `<...>`:

| Value | From |
|---|---|
| `<vm address>` and `<vm user>` | Step 1 |
| `<private key file>` | Step 1 |
| `<database server>`, `<database user>` and `<database password>` | Step 2 |
| `<version>` | Your supplier |

## Step 1: Create the VM

1. In the Azure portal, select **Create a resource › Virtual machine**.
2. Choose the image **Ubuntu Server 24.04 LTS**, architecture **x64**.
3. Choose a size. Start with 2 vCPUs and 8 GB of memory, and use a larger size if you process many documents.
4. For **Authentication type**, choose **SSH public key**, and enter a user name. Download the private key file when Azure offers it.
5. Set the disk size to at least 64 GB. Uploaded documents are stored on it.
6. Create the VM. Open its public IP address and make sure that the assignment is **Static**, so that it never changes.
7. In the VM's **Networking** settings, set the inbound rules:

| Port | Allow from | For |
|---|---|---|
| 22 | Your own IP address only | SSH |
| 80 | Any | Getting the certificate, and forwarding to HTTPS |
| 443 | Any | Bold IDP |

8. At your DNS provider, add an **A** record for your DNS name with the VM's public IP address.

**Check:** Sign in to the VM from your computer:

```bash
ssh -i <private key file> <vm user>@<vm address>
```

The prompt changes to `<vm user>@<vm name>:~$`. If `ssh` refuses the key because its permissions are too open, run `chmod 400 <private key file>` on macOS or Linux. On Windows, move the file into your user folder.

Then, on the VM, check the DNS name:

```bash
getent hosts idp.example.com
```

It must show the VM's public IP address. A new DNS record can need some time.

## Step 2: Create the database server

1. In the Azure portal, create an **Azure Database for PostgreSQL flexible server**, in the same region as the VM.
2. Choose PostgreSQL version **18** and PostgreSQL authentication, and enter an administrator name and password. Use only letters and numbers in the password, at least 16 of them. Characters such as `;` and `'` would break the settings in Step 5.
3. Under **Networking**, choose **Public access (allowed IP addresses)** and add a firewall rule with the VM's public IP address as start and end address. If your company requires private access, connect the server to the VM's virtual network instead.
4. When it is created, copy the server name. It ends in `.postgres.database.azure.com`.

On the VM, install the PostgreSQL client and create the database:

```bash
sudo apt update
sudo apt install -y postgresql-client
psql "host=<database server> port=5432 dbname=postgres user=<database user> sslmode=require" -c "CREATE DATABASE boldidp;"
```

**Check:** After you enter the password, the last line is `CREATE DATABASE`. A warning that the server has a newer major version than `psql` is normal.

You do not create any tables. The server does that when it starts.

## Step 3: Install Docker

On the VM:

```bash
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

**Check:**

```bash
sudo docker run --rm hello-world
sudo docker compose version
```

The first command shows `Hello from Docker!`, the second a version number.

## Step 4: Get the server image

Use the way that matches what you received.

**A name on Docker Hub:** on the VM, download the image and give it the short name that the next steps use:

```bash
sudo docker pull <server image>:<version>
sudo docker tag <server image>:<version> bold-idp-server:<version>
```

**An image file:** on your computer, in the folder with the file, copy it to the VM:

```bash
scp -i <private key file> bold-idp-server.tar <vm user>@<vm address>:
```

Then load it on the VM:

```bash
sudo docker load -i ~/bold-idp-server.tar
```

**Check:** `sudo docker images` lists `bold-idp-server`. The value under **TAG** is the version for the next step.

## Step 5: Enter your settings

On the VM, create the folder and the settings file:

```bash
mkdir -p ~/bold-idp && cd ~/bold-idp
touch .env && chmod 600 .env
nano .env
```

Paste these lines and replace the values. Keep the single quotes. `DOMAIN` is the name only, without `https://`.

```ini
BOLDIDP_VERSION='<version>'
DOMAIN='idp.example.com'
POSTGRES_CONNECTION_STRING='Host=<database server>;Port=5432;Database=boldidp;Username=<database user>;Password=<database password>;SSL Mode=Require'
SYNCFUSION_LICENSE_KEY='<Syncfusion licence key>'
ADMIN_EMAIL='<your email>'
ADMIN_PASSWORD='<first password>'
```

Choose a strong first password without the characters `'`, `"` and `\`. To save in `nano`, press **Ctrl+O**, **Enter**, then **Ctrl+X**.

Now add the encryption key. The command adds it only if the file has none, so it is safe to repeat:

```bash
grep -q '^ENCRYPTION_KEY=' .env || echo "ENCRYPTION_KEY=$(openssl rand -base64 32)" >> .env
```

**Check:** `grep -c "=" .env` shows `7`.

**Caution:** Show the key with `grep ENCRYPTION_KEY .env` and keep a copy in a safe place outside the VM. If it is lost or changed, every secret it encrypts must be entered again, and older audit entries no longer verify.

## Step 6: Create the container files

Stay in the folder `~/bold-idp`. If you signed in again, run `cd ~/bold-idp` first. Paste each block as a whole. There is nothing to change in them.

```bash
cat << 'EOF' > docker-compose.yml
services:
  api:
    image: bold-idp-server:${BOLDIDP_VERSION}
    container_name: bold-idp-server
    restart: unless-stopped
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      Database__Provider: PostgreSql
      Database__ConnectionString: ${POSTGRES_CONNECTION_STRING}
      Storage__Provider: Local
      Integrations__SecretEncryptionKey: ${ENCRYPTION_KEY}
      ApiIntake__DataProtectionKeysPath: /var/lib/boldidp/keys
      App__PublicUrl: https://${DOMAIN}
      Identity__BootstrapAdmin__Name: Administrator
      Identity__BootstrapAdmin__Email: ${ADMIN_EMAIL:-}
      Identity__BootstrapAdmin__Password: ${ADMIN_PASSWORD:-}
      Email__Host: ${EMAIL_HOST:-}
      Email__Port: ${EMAIL_PORT:-587}
      Email__Username: ${EMAIL_USERNAME:-}
      Email__Password: ${EMAIL_PASSWORD:-}
      Syncfusion__LicenseKey: ${SYNCFUSION_LICENSE_KEY}
    volumes:
      - boldidp-data:/var/lib/boldidp
      - boldidp-files:/var/lib/boldidp/files

  https:
    image: caddy:2
    container_name: bold-idp-https
    restart: unless-stopped
    environment:
      DOMAIN: ${DOMAIN}
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./certs:/certs:ro
      - caddy-data:/data
    depends_on:
      - api

volumes:
  boldidp-data:
  boldidp-files:
  caddy-data:
EOF
```

```bash
mkdir -p certs
cat << 'EOF' > Caddyfile
{$DOMAIN} {
	@server path /api/* /health/*
	handle @server {
		reverse_proxy api:8080
	}
	handle {
		respond 404
	}
}
EOF
```

The `https` container sends `/api` and `/health` to the server. Every other address answers `404` until you add a user interface.

**Check:** `sudo docker compose config --quiet` shows nothing. A message about a variable that is not set means that a line is missing in `.env`.

### If the VM cannot be reached from the internet

The certificate is then not created automatically. Get one for your DNS name from your company, and put it in `~/bold-idp/certs` as `server.crt` (with the intermediate certificates) and `server.key`. In `Caddyfile`, add this line directly below the first line:

```text
	tls /certs/server.crt /certs/server.key
```

## Step 7: Start the server

```bash
cd ~/bold-idp
sudo docker compose up -d
sleep 30
sudo docker compose ps
sudo docker compose logs api | grep -E "Database ready|license check"
```

**Check:**

1. Both containers show `Up`. None shows `Restarting`.
2. The log shows `Database ready` and `Syncfusion license check: Valid.`
3. This command, with your DNS name, shows `Healthy` or `Degraded`:
   ```bash
   curl https://idp.example.com/health/ready
   ```

`Degraded` is normal when the built-in review thresholds are used. On the first start, one error in the log about `__EFMigrationsHistory` is normal too: the table did not exist yet.

## Step 8: Test the sign-in and a restart

1. On the VM, sign in once through the API with the values from `.env`:

   ```bash
   cd ~/bold-idp
   ( . ./.env; curl -s -o /dev/null -w "%{http_code}\n" "https://$DOMAIN/api/v1/auth/login" \
     -H "Content-Type: application/json" \
     -d "{\"email\":\"$ADMIN_EMAIL\",\"password\":\"$ADMIN_PASSWORD\"}" )
   ```

   It must show `200`. `401` means that the email or password is wrong.
2. If you copied an image file, delete it: `rm ~/bold-idp-server.tar`.
3. Restart the VM with `sudo reboot`. The server starts again by itself.

**Check:** After two minutes, `curl https://idp.example.com/health/ready` shows `Healthy` or `Degraded` again.

## Add a user interface

The server is ready. Continue with the user interface that you use:

| You use | Continue with |
|---|---|
| The Bold IDP web app | [Deploy the web app on an Azure Linux VM](./web-app-azure-linux-vm) |
| Your own UI | [Add your own UI on the Azure VM](../../build-your-ui/go-live#add-your-own-ui-on-the-azure-vm) |

**Important:** After the first sign-in, set a new password and delete the lines `ADMIN_EMAIL` and `ADMIN_PASSWORD` from `~/bold-idp/.env`. Then run `sudo docker compose up -d`.

## Update to a new version

1. Make a backup. See [Backup and restore](./backup#azure-linux-vm).
2. Get the new server image, as in Step 4. If you use the Bold IDP web app, get its new image too, as in [Step 1 of its page](./web-app-azure-linux-vm#step-1-get-the-web-app-image). Both use the same version.
3. In `~/bold-idp/.env`, change `BOLDIDP_VERSION` to the new version.
4. Run:
   ```bash
   cd ~/bold-idp
   sudo docker compose up -d
   ```
5. Do the check of Step 7 again.

**Caution:** Never run `docker compose down -v`. It deletes the volumes, and with them all documents. To stop Bold IDP, run `sudo docker compose stop`.

## Next steps

- [Back up](./backup#azure-linux-vm) the database, the documents and the encryption key.
- [Set up email](../configuration#first-administrator-and-email) for invitations and password resets. In `.env`, add `EMAIL_HOST`, `EMAIL_USERNAME` and `EMAIL_PASSWORD`, then run `sudo docker compose up -d`.
- Invite users, in the [web app](../administration#users-and-invitations) or [through the API](../../api/users-and-passwords).
