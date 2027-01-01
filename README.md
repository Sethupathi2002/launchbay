# LaunchBay

Windows and Android apps, ready to install. This repository holds only installable files and version information, no source code.

## ChatHub for Windows

WhatsApp, Instagram, Snapchat, Telegram, LinkedIn, Naukri and 112 more services in one window, with their icons on the left.

| Download (version 1.14.0) | What you get |
| --- | --- |
| [**chathub-v1.14.0.exe**](https://github.com/Sethupathi2002/launchbay/releases/download/chathub-v1.14.0/chathub-v1.14.0.exe) | ChatHub without AI. Pick this one if you are not sure. |
| [**chathub-ai-key-v1.14.0.exe**](https://github.com/Sethupathi2002/launchbay/releases/download/chathub-v1.14.0/chathub-ai-key-v1.14.0.exe) | ChatHub with suggested replies. Needs your own Anthropic API key. |

[Release page](https://github.com/Sethupathi2002/launchbay/releases/tag/chathub-v1.14.0)

### What it does
- Pick your services with the + button, add any site by its link, and make your own groups. Drag icons and groups into the order you like.
- Blocks ads and trackers (uBlock Origin Lite, downloaded at first start).
- Windows notifications, and it keeps running near the clock when closed.
- Several accounts of the same app.
- Downloads list, zoom, find, mute and do not disturb, PIN lock, start with Windows.
- Chrome extensions, including NordPass.
- Updates itself.

### Install
1. Download one of the two files above and run it. There is no installer. It needs Windows 10 or 11 with the WebView2 runtime, which Windows 11 already has.
2. If Windows says it protected your PC, choose **More info**, then **Run anyway**. The file is not code-signed.
3. Press + and switch on the services you want.

To quit fully, right-click the icon near the clock.

### Suggested replies (AI version only)
1. Create an API key at [console.anthropic.com](https://console.anthropic.com). Anthropic bills you for what you use.
2. Open a chat, press the AI button in the top bar, paste the key and press **Save key**.
3. Press **Suggest**. A reply you pick is put in the message box; you press send yourself.

The key is kept on your computer, locked to your Windows account. The chat you ask about, sometimes with a picture of it, is sent to Anthropic. Messages shown in open chats are also saved on your computer so you can read them later (the clock button). The AI version is new and has not been widely tried.

## Android apps

| App | ID | Latest | Download |
| --- | --- | --- | --- |
| BookBell | `bookbell` | v13.0 | [Download](https://github.com/Sethupathi2002/launchbay/releases/download/bookbell-v13.0/bookbell-v13.0.apk) |
| CineCircle | `cinecircle` | v2.0 | [Download](https://raw.githubusercontent.com/Sethupathi2002/launchbay/main/cinecircle/cinecircle-v2.0.apk) ([notice](cinecircle/NOTICE.md)) |
| Kural (test build) | `kural` | v0.1 | [Download](https://raw.githubusercontent.com/Sethupathi2002/launchbay/main/kural/kural-v0.1.apk) ([notice](kural/NOTICE.md)) |
| Nalam Unavu | `nalam-unavu` | v1.6 | [Download](https://github.com/Sethupathi2002/launchbay/releases/download/nalam-unavu-v1.6/nalam-unavu-v1.6.apk) |

## Installing an Android app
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
Kural also keeps its APK in `kural/`.

BookBell was first published as Train Ticket Reminder. Its update file stays at `irctc-ticket-reminder/latest.json` so that installed copies keep receiving updates.
