# Installing InventreeManager

Every push to `main` publishes a GitHub release with two files:

- `inventreemanager-v<version>-build.<n>.apk` — for Android
- `inventreemanager-v<version>-build.<n>-unsigned.ipa` — for iOS, **unsigned**

Download the latest from
https://github.com/qasimgulzar/inventree-management-app/releases/latest

## Android

1. Download the `.apk` on your phone (or transfer it).
2. Allow installation from the source you used (browser / file manager).
3. Open the file and install.

The APK is signed with the Flutter debug keystore. It installs and runs fine, but Android treats
it as a different app from any future release-signed build — switching signing keys requires an
uninstall (which clears saved servers). If you need a stable signing key, build it yourself
(see [Building from source](Building-from-source)).

## iOS (unsigned IPA)

The IPA has no code signature, so it cannot be installed as-is. Re-sign it first:

- **Xcode** — unzip, then sign `Payload/Runner.app` with your development team and install to a
  connected device.
- **Sideloadly** — drag the IPA in, sign with your Apple ID, install over USB.
- **AltStore / SideStore** — sideload the IPA and let the app re-sign it periodically.

A free Apple ID signature expires after 7 days; re-sign through the same tool to extend it.

## After installing

On first launch you land on the login screen. Sign in with username & password (the app
exchanges them for an API token) or paste an existing token — see
[Using the app](Using-the-app). Only the server address and token are saved; your password is
never stored.
