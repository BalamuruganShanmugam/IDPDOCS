---
title: "Authentication"
description: "Authenticate API requests with an API key, and optionally sign them with HMAC-SHA256."
sidebar:
  badge:
    text: "Updated"
    variant: "note"
---

## API key

Send the API source's key in the `X-Api-Key` header on every request:

```
X-Api-Key: bdi_…
```

The key works only for its own API source. Bold IDP does not store the key itself, so nobody can look it up later.

**Caution:** Never put the key in browser code or in Git.

### Save the key on your computer

The examples in this guide do not contain the key. They read it from an environment variable, a value that your terminal keeps and gives to the programs you start in it.

| Variable | Value | Needed |
|---|---|---|
| `BOLDIDP_API_KEY` | The API key, which starts with `bdi_` | Always |
| `BOLDIDP_HMAC_SECRET` | The HMAC secret, which starts with `bdi_hs_` | Only when [signing](#hmac-request-signing) is on |

Set them before you run an example. In macOS, Linux or Git Bash:

```bash
export BOLDIDP_API_KEY="bdi_…"
export BOLDIDP_HMAC_SECRET="bdi_hs_…"
```

In Windows PowerShell:

```powershell
$env:BOLDIDP_API_KEY = "bdi_…"
$env:BOLDIDP_HMAC_SECRET = "bdi_hs_…"
```

They are gone when you close the terminal. On a real server, set them where your program runs, for example in its Docker or service settings, or read them from a vault.

You choose these names yourself. They are used only by your program and are not settings of the Bold IDP server.

**Note:** On Windows, run the cURL examples in Git Bash. They do not work in PowerShell.

## HMAC request signing

You need this only when **Require HMAC signature** is on for the source. Each upload then also has a **signature**. It proves two things: the request comes from someone who has the secret, and nobody changed it on the way.

Send these two headers:

| Header | Value |
|---|---|
| `X-Timestamp` | The current time in Unix seconds, for example `1797512345`. It may differ from the server clock by up to 300 seconds |
| `X-Signature` | `sha256=`, then the HMAC-SHA256 of the signed bytes in lowercase hex |

### How to compute the signature

1. Build the complete request body (the multipart form) as bytes.
2. Put the timestamp and a dot in front of it: `{timestamp}.` and then the body. These are the bytes to sign.
3. Use the whole HMAC secret as the key, including `bdi_hs_`, as UTF-8.
4. Calculate the HMAC-SHA256, and write it in lowercase hex.
5. Send exactly the bytes that you signed. If your HTTP library builds the body again, the signature is wrong.

```python
import hmac, hashlib, time, os

ts = str(int(time.time()))
sig = hmac.new(os.environ["BOLDIDP_HMAC_SECRET"].encode(),
               ts.encode() + b"." + body,     # body = the exact request bytes
               hashlib.sha256).hexdigest()
headers = {"X-Timestamp": ts, "X-Signature": "sha256=" + sig}
```

For complete programs in cURL, C#, Node.js and Python, see [API source endpoints](./api-source-endpoints#complete-examples-signed).

**Important:** The clock of your computer must be right. If it is more than 5 minutes off, you get `401 SignatureExpired`.

## Allowed IP addresses

An administrator can limit a source to some IP addresses. Requests from other addresses then get `403 IpNotAllowed`, even with a valid key.

## Sign in for setup and review

An API key can only send documents and read their results. For all other requests, a person signs in with email and password. See [Sign in without a UI](../build-your-ui/sign-in#sign-in-without-a-ui).

## If something goes wrong

| You see | Cause and fix |
|---|---|
| `401 ApiKeyMissing` | The `X-Api-Key` header is missing |
| `401 ApiKeyInvalid` | The key is wrong or was replaced, or it belongs to another source |
| `401 SignatureMissing` | Signing is on, but `X-Timestamp` or `X-Signature` is missing |
| `401 SignatureInvalid` | You signed other bytes than you sent, or used only a part of the secret |

## Client ID and secret (OAuth 2.0): planned

Signing in with a client ID and secret (OAuth 2.0) is **not available in Bold IDP v1.0.0**. Use the API key.
