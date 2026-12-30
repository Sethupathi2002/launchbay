# LaunchBay

Android apps, ready to install. This repository holds only installable files and version information, no source code.

## Apps

| App | ID | Latest | Download |
| --- | --- | --- | --- |
| Train Ticket Reminder | `irctc-ticket-reminder` | v8.0 | [Download](https://github.com/Sethupathi2002/launchbay/releases/download/irctc-ticket-reminder-v8.0/irctc-ticket-reminder-v8.0.apk) |

## Installing
Download the APK on an Android phone, open it, and allow installing from that source. Apps that check for updates will offer newer versions themselves; Android asks you to confirm each one.

## How releases are named
Every app has its own ID, and everything about it carries that ID, so apps never pick up each other's updates.

| Item | Pattern | Example |
| --- | --- | --- |
| Release title | `<App name> v<version>` | Train Ticket Reminder v8.0 |
| Tag | `<id>-v<version>` | `irctc-ticket-reminder-v8.0` |
| APK file | `<id>-v<version>.apk` | `irctc-ticket-reminder-v8.0.apk` |
| Update file | `<id>/latest.json` | `irctc-ticket-reminder/latest.json` |

Do not rely on GitHub's "latest release" label: it is the newest release of any app.

## Adding a new app
1. Choose a short ID in lowercase with hyphens, and add a row to the table above.
2. Publish a release named as above with the APK attached.
3. If the app updates itself, add `<id>/latest.json` with `package`, `versionCode`, `versionName`, `apkUrl` and `sha256`, and have the app read only that file. Raise `versionCode` for every release and sign every release with the same key.
