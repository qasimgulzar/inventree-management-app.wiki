# Using InventreeManager

## Servers

The app works with one or more InvenTree servers. Each saved server stores **only** its address
and a long-lived API token — usernames and passwords are never saved.

### Signing in for the first time

1. Enter the server address, e.g. `https://inventree.example.com` (no trailing slash needed).
2. Sign in with username & password — the app creates an API token named `InventreeManager` via
   `GET /api/user/me/token/` and stores it. InvenTree issues a new token each time you sign in
   this way; revoke unused ones in your profile if you reinstall often.
3. Or tap **Use an API token instead** and paste a token (with or without the `Token ` prefix).

Addresses you used before are remembered as suggestions on the login screen, even after their
server entry is removed.

### Switching servers

Tap the server icon in the parts screen app bar to see saved servers (the active one is
checked), pick another server, **Add server…**, or **Manage servers…**. Switching reloads the
parts list from the chosen server.

### Managing servers

**Manage servers** (gear icon) lists saved servers with the active one marked. The menu on each
row offers:

- **Edit** — change the address or replace the token (includes a connection test).
- **Sign in again** — re-authenticate and refresh the stored token.
- **Remove** — deletes the saved server (the address stays as a suggestion). Removing the last
  server returns you to the login screen.

The server form can **Test** the connection before saving; it reports
`Connected: N products, M without image.` Adding a new server requires a successful test.

## Taking and uploading photos

1. The parts grid opens with **Only without image** enabled, so every tile needs a photo.
2. Tap a tile (or its **Add photo** label) and choose **Take photo** or **Choose from gallery**.
3. The photo is compressed to WebP (resize toward 1280 px, quality 80, EXIF stripped,
   auto-rotated).
4. Check the preview and its size, then tap **Upload**. The tile updates in place with a green
   check and the missing count decreases.

Uploads use `PATCH /api/part/{pk}/` with a multipart `image` field; the original image on the
server is replaced.

## Searching and filtering

- **Search products** — case-insensitive substring match on part names.
- **Only without image** — a part counts as missing a photo when its thumbnail is null, empty,
  or the backend's blank-image sentinel.

## Creating parts

Tap the **+** button on the parts grid.

- **Name** (required), **Description**, **IPN** stay optional.
- **Category** — optional; the picker is a searchable tree.
- **Component type** — Resistor / Capacitor / Other. Choosing a type seeds sensible KiCad
  symbol and footprint values (e.g. `Device:R` for resistors).
- **Symbol / Footprint** — dropdowns populated from bundled KiCad metadata (~22.8k symbols and
  ~14.3k footprints), with **Enter manually…** for anything else. Resistor and Capacitor filter
  to their own parts; Other lists everything.
- **Value** — plain text row for the schematic value.
- **Add parameter** — attach any other existing parameter template, including those of the
  chosen category.
- **Add photo** — optional; the image is uploaded in the same multipart create request, so a
  failed create leaves no partial part behind.

If the server does not have the `Symbol`, `Footprint`, or `Value` templates yet, the app creates
them when the form loads (`POST /api/parameter/template/`, `model_type: part`). This requires a
token with template-add permission; without it the row is simply not shown. Parameter values are
written with `POST/PATCH /api/parameter/` and require parameter permissions.

## Offline behavior

The app needs the server for everything except the KiCad pickers: the symbol/footprint dataset
is bundled with the app and needs no network.
