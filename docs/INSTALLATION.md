# Installing Platform

Platform is a technical beta for macOS 14 or later. The app is ad-hoc signed,
not notarised by Apple, and not distributed through the Mac App Store.

## Install

1. Download the `Platform-macOS-universal-*.zip` asset from the
   [latest GitHub release](https://github.com/OI1ver/Platform/releases/latest).
2. Open the ZIP and move `Platform.app` to your Applications folder.
3. In Finder, control-click `Platform.app` and choose **Open**.
4. Confirm **Open** in the macOS warning.
5. Platform appears as a train icon in the menu bar and does not add a Dock icon.

You should only need the control-click flow on first launch. Do not disable
Gatekeeper globally and do not run commands copied from unofficial download
sites.

## Verify the download

Download `SHA256SUMS.txt` from the same release as the ZIP and keep both files
in the same folder. If they are in Downloads, run:

```sh
cd ~/Downloads
shasum -a 256 -c SHA256SUMS.txt
```

The ZIP filename should be followed by `OK`. Keep the ZIP's original filename
so the checksum tool can find it. If verification fails, do not open the ZIP;
download both files again from the same release.

## Updates

Use **Check for Updates…** from Platform's menu. Update archives are signed with
Sparkle's EdDSA signing independently of the app's Apple code signature.

Development builds made before the GitHub update feed was configured cannot
update themselves and must be replaced manually once.

## Uninstall

Quit Platform, then move it from Applications to the Bin. Platform stores
preferences locally and an anonymous installation identifier in Keychain. You
may remove the related Keychain item separately in Keychain Access if desired.
