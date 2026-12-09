# InventreeManager

A small Flutter app for Android and iOS that catalogues product photos in an
[InvenTree](https://inventree.org) instance. It shows you exactly which products are missing an
image and lets you capture or pick a photo for each one — compressed to WebP and uploaded in a
couple of taps. You can also create new parts from the phone with KiCad-assisted parameters.

> **Core loop:** find parts with no photo → take a photo → upload it.

## Screenshots

| Parts grid | Photo source | Upload preview | Server switcher |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/qasimgulzar/inventree-management-app/main/docs/screenshots/01-parts.png" width="200"> | <img src="https://raw.githubusercontent.com/qasimgulzar/inventree-management-app/main/docs/screenshots/02-photo-source.png" width="200"> | <img src="https://raw.githubusercontent.com/qasimgulzar/inventree-management-app/main/docs/screenshots/03-upload.png" width="200"> | <img src="https://raw.githubusercontent.com/qasimgulzar/inventree-management-app/main/docs/screenshots/04-server-switcher.png" width="200"> |

| Manage servers | Add server | API token form | Add part |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/qasimgulzar/inventree-management-app/main/docs/screenshots/05-servers.png" width="200"> | <img src="https://raw.githubusercontent.com/qasimgulzar/inventree-management-app/main/docs/screenshots/06-add-server.png" width="200"> | <img src="https://raw.githubusercontent.com/qasimgulzar/inventree-management-app/main/docs/screenshots/07-server-token.png" width="200"> | <img src="https://raw.githubusercontent.com/qasimgulzar/inventree-management-app/main/docs/screenshots/08-add-part.png" width="200"> |

## Features

- **Parts grid** — every part sorted by name, with stock badges and a search box.
- **"Only without image" filter** — on by default; shows exactly what needs a photo.
- **Camera or gallery** — take or pick a photo per part tile.
- **Automatic compression** — resize toward ~1280 px, WebP at quality 80, EXIF stripped,
  auto-rotated. Typical result is well under 100 KB.
- **Preview before upload** — the confirmation dialog shows the compressed image and its size.
- **Multiple servers** — save several InvenTree instances as address + API token (usernames and
  passwords are never stored). Switch servers from the parts screen, add more while signed in.
- **Add parts** — name, description, IPN, category, parameter values, and an optional photo in
  the same create request.
- **KiCad-backed parameters** — `Symbol`/`Footprint` dropdowns populated from bundled metadata
  for every KiCad symbol and footprint library, fully offline. Missing `Symbol`/`Footprint`/
  `Value` templates are created on the server automatically.

## Quick links

| Page | Contents |
|---|---|
| [Installing](Installing) | Download the APK / unsigned IPA and install on a device |
| [Using the app](Using-the-app) | Servers, photo workflow, creating parts |
| [Building from source](Building-from-source) | Requirements, commands, tests, releases |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | Connection, signing, and permission issues |

## Links

- Source code: https://github.com/qasimgulzar/inventree-management-app
- Releases: https://github.com/qasimgulzar/inventree-management-app/releases/latest
- Specification: https://github.com/qasimgulzar/inventree-management-app/blob/main/SPECIFICATION.md
