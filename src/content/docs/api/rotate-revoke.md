---
title: "Rotate and revoke credentials"
description: "Change an API key or HMAC secret without stopping uploads."
---

Change a key from time to time, and at once when someone else may have seen it. An administrator does this in **Integrations › REST API**. To do it with requests, see [Set up an API source through the API](./api-source-setup#get-a-new-api-key).

![If a key may have leaked, regenerate with grace None; otherwise regenerate with a grace period, deploy the new value, then revoke the old one.](../../../assets/flow-rotate.svg)

## Change a key without stopping uploads

The old and the new key both work for some time. You use this time to update your program.

1. The administrator opens the API source and clicks **Regenerate** for the API key or the HMAC secret.
2. They choose how long the old value still works: **None**, **1 hour**, **24 hours** (default) or **7 days**.
3. They copy the new value. It is shown only once.
4. You save the new value where your program reads it, and restart the program if needed.
5. Send a test document. When it works, the administrator can click **Revoke now** to end the old value early.

## A key may have leaked

1. Click **Regenerate** and choose **None**. The old value stops working at once.
2. Give the new value to your program. Until then, its uploads fail.
3. Look at the **Requests** list of the source and at the audit log. Check for requests that are not yours.

## Stop a source

| Action | What happens |
|---|---|
| **Disable** | Every request gets `403 SourceDisabled` until the source is enabled again |
| **Delete source** | The key and the secret stop working at once. Documents that were already received stay |
