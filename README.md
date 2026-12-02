# TermDeck releases

Installers for **TermDeck**, a MobaXterm-style terminal and session manager for macOS and Windows with a built-in FortiGate toolkit. The source code is in a private repo; this repo only holds releases.

## Download

Get the files from the [latest release](https://github.com/greenjeremy/termdeck-releases/releases/latest):

| System | File |
|---|---|
| macOS 12+ (Apple Silicon and Intel) | `TermDeck-<version>-mac.dmg` |
| Windows 10/11 x64, installer | `TermDeck-<version>-win-x64-setup.exe` |
| Windows 10/11 x64, portable | `TermDeck-<version>-win-x64-portable.exe` |

The builds aren't signed with an Apple Developer ID or a Windows code-signing certificate yet. The first time you open TermDeck, approve it once: on macOS, System Settings → Privacy & Security → **Open Anyway**; on Windows, SmartScreen → **More info → Run anyway**.

## Updates

From version 1.8, TermDeck checks this repo for new versions and offers **Install & restart**. `latest.json` is the update feed. TermDeck only installs an update if the feed carries TermDeck's release signature and each file matches its SHA-512. `TermDeck-<version>-mac-update.zip` is the macOS app used for self-updates; to install by hand, use the DMG.
