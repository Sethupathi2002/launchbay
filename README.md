# LaunchBay

Android apps, ready to install. This repository holds only installable files and version information, no source code.

## Apps

| App | ID | Latest | Download |
| --- | --- | --- | --- |
| BookBell | `bookbell` | v11.1 | [Download](https://github.com/Sethupathi2002/launchbay/releases/download/bookbell-v11.1/bookbell-v11.1.apk) |
| CineCircle | `cinecircle` | v1.8 | [Download](https://raw.githubusercontent.com/Sethupathi2002/launchbay/main/cinecircle/cinecircle-v1.8.apk) ([notice](cinecircle/NOTICE.md)) |

## Installing
Download the APK on an Android phone, open it, and allow installing from that source. Apps that check for updates will offer newer versions themselves; Android asks you to confirm each one.

## How releases are named
Every app has its own ID, and everything about it carries that ID, so apps never pick up each other's updates.

| Item | Pattern | Example |
| --- | --- | --- |
| Release title | `<App name> v<version>` | BookBell v9.0 |
| Tag | `<id>-v<version>` | `bookbell-v9.0` |
| APK file | `<id>-v<version>.apk` | `bookbell-v9.0.apk` |
| Update file | `<id>/latest.json` | `bookbell`, see below |

Do not rely on GitHub's "latest release" label: it is the newest release of any app.

## Adding a new app
1. Choose a short ID in lowercase with hyphens, and add a row to the table above.
2. Publish a release named as above with the APK attached.
3. If the app updates itself, add `<id>/latest.json` with `package`, `versionCode`, `versionName`, `apkUrl` and `sha256`, and have the app read only that file. Raise `versionCode` for every release and sign every release with the same key.

CineCircle keeps its APK in `cinecircle/` instead of attaching it to a release.

BookBell was first published as Train Ticket Reminder. Its update file stays at `irctc-ticket-reminder/latest.json` so that installed copies keep receiving updates.
