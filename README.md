# Mac app releases

Downloads and automatic-update feeds for Matt Wallington's personal Mac apps. This repo holds no source code: only signed, notarized app archives attached to GitHub Releases, published by each app's release workflow.

| App | Release tags | Update feed |
|---|---|---|
| Disk Tracker | `disk-tracker-v<version>` | `https://github.com/mattwallington/mac-app-releases/releases/download/disk-tracker-feed/appcast.xml` |
| Daymark | `daymark-v<version>` | `https://github.com/mattwallington/mac-app-releases/releases/download/daymark-feed/appcast.xml` |

Each app also keeps a fixed `<app>-feed` release whose `appcast.xml` is replaced on every release, so apps never depend on which release GitHub marks as "latest".
