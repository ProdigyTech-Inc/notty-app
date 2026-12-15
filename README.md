# Notty

Fast, native notes for macOS, Linux, iPhone, iPad and Android.

Notty is built natively for each platform: SwiftUI on Apple devices, GTK 4 and libadwaita on Linux, and Jetpack Compose on Android. Your notes stay on your device and work fully offline.

This repository holds the **downloads and release notes**. The app's source code isn't public.

## Download

Get the latest version from **[Releases](https://github.com/ProdigyTech-Inc/notty-app/releases/latest)**.

| Platform | File | Requires |
|---|---|---|
| macOS | `Notty-<version>-macos-arm64.dmg` | Apple silicon, macOS 14 or later |
| Linux | `notty-<version>-linux-x86_64.tar.gz` | x86_64, GTK 4.18 and libadwaita 1.7 or later (e.g. Fedora 42, Ubuntu 25.04, Arch) |

iPhone, iPad and Android versions will be in the App Store and Google Play.

## Install

**macOS:** open the `.dmg` and drag Notty to **Applications**. Notty updates itself only from Applications.

**Linux:**

```sh
tar xzf notty-*-linux-x86_64.tar.gz
cd notty-*-linux-x86_64
./install.sh            # installs ~/.local/bin/notty and adds Notty to your applications menu
```

You can also run `./notty` straight from the unpacked folder. To remove it, run `./install.sh --uninstall`. Your notes are kept.

## Updates

Notty checks for a new version when it starts and every few hours after that. When an update is ready, a notice appears at the bottom of the sidebar. The update installs when you quit Notty, or right away if you click **Restart**. To check by hand, use **Check for Updates** (the macOS app menu, or the Linux main menu). You can turn automatic checks off in Settings on macOS or Preferences on Linux.

Every download and the update manifest are signed. Notty only installs an update whose signature matches the key built into it. Copies installed by a package manager, Flatpak or an app store are left to that package manager or store to update.

### Verify a download yourself

The releases are signed with [minisign](https://jedisct1.github.io/minisign/). The public key is in [`minisign.pub`](minisign.pub):

```
RWTzltL5/8o3NDFD053qSlc3kjDdfziBVcS6vwFJWJ0rN3bZ9y/LNIij
```

```sh
minisign -Vm notty-<version>-linux-x86_64.tar.gz -P RWTzltL5/8o3NDFD053qSlc3kjDdfziBVcS6vwFJWJ0rN3bZ9y/LNIij
```

## Your notes

Your notes are stored in a local database. Updates never touch it.

| Platform | Location |
|---|---|
| macOS | `~/Library/Application Support/Notty/` |
| Linux | `~/.local/share/notty/` |

You can export all your notes at any time, as Markdown and re-importable JSON, with **Export Notes…** (the macOS File menu, or the Linux main menu).

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/ProdigyTech-Inc/notty-app/issues). Include your platform and Notty version (shown in About).
