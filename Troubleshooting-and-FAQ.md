# Troubleshooting and FAQ

## The app cannot reach my server

- Use the full address including scheme, e.g. `https://inventree.example.com` — not just the
  hostname. A trailing slash is fine.
- HTTPS uses system trust; self-signed certificates are not accepted. Use a properly trusted
  certificate (or a tunnel/reverse proxy with one).
- Plain HTTP is allowed (Android enables cleartext traffic), so `http://192.168.1.10:8000`
  works on a LAN — but only use it on networks you trust.
- From an Android emulator, your host machine is `10.0.2.2`.

## Sign-in fails but the server works in a browser

- Check the version: the app calls `GET /api/user/me/token/` and falls back to
  `POST /api/user/token/`. Very old InvenTree releases only support the fallback.
- If you signed in with username & password and later changed the password, use
  **Manage servers → Sign in again** to refresh the stored token.

## Upload fails with 401/403

The stored API token was revoked or lacks permission. Use **Manage servers** to edit the
server and replace the token, or sign in again. Uploads require part change permission;
creating parameter templates requires template-add permission (without it, the Symbol/
Footprint/Value rows are simply hidden and nothing else is affected).

## Upload fails with 413 or the request times out

Photos are normally well under 100 KB after compression. If your server rejects the request,
check the reverse proxy's body-size limit and timeouts (e.g. nginx `client_max_body_size`).

## Why are only some photos updated in the grid?

Uploads replace the image on the server (`PATCH /api/part/{pk}/`); other thumbnails may be
cached by InvenTree — pull to refresh the grid, and clear the server's thumbnail cache if the
old image persists in the web UI.

## The iOS IPA will not install

It is unsigned. Re-sign it with Xcode, Sideloadly, or AltStore before installing. Free Apple ID
signatures expire after 7 days — re-sign to extend.

## Is my username or password stored?

No. Only server addresses and API tokens are written to `SharedPreferences`
(key `server_registry_v2`). Tokens are stored in plain text — anyone with access to the
device's app data can read them. Remove a server (Manage servers → Remove) to delete its token
from the device, and revoke the token on the server side.

## Does the app need internet for the KiCad dropdowns?

No. The symbol/footprint dataset is bundled and works offline.

## Where is the specification?

https://github.com/qasimgulzar/inventree-management-app/blob/main/SPECIFICATION.md — the
as-built spec with requirement IDs (FR-1 … FR-28) and diagrams.

## How do I report a bug or request a feature?

Open an issue: https://github.com/qasimgulzar/inventree-management-app/issues
