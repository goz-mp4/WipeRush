# WipeRush

Watch a Rust server for a wipe and ask Steam to join when the server comes back online. WipeRush runs on Windows x64.

**[Download the latest Windows release](https://github.com/goz-mp4/WipeRush/releases/latest)** · [All releases](https://github.com/goz-mp4/WipeRush/releases)

## Get started

1. Under **Assets**, download the file ending in **Windows-x64.zip**. Extract it to a folder you can write to.
2. Sign in to Steam and open **WipeRush.exe**. Keep the filename unchanged so updates can replace it.
3. Open **Server browser**, find your server and choose **Add & select**.
4. Check the estimated local wipe time on **Dashboard**. Select **Arm for wipe** to start watching for a restart.

Auto-arm and early Rust launch are enabled by default. Adjust them under **Settings**. Only the selected server is monitored for immediate joins. Closing the window normally leaves WipeRush in the notification area. Right-click the W icon and choose **Quit** to stop it.

**Test wipe sends a real join request.** Wipe estimates depend on server information. WipeRush cannot guarantee a queue position or bypass admission rules.

## Find an upcoming wipe

Open **Server browser → Wiping soon** to search the next seven days. Filter by region and time, then choose **Add & select**. WipeRush combines regional and worldwide listings from [Wipe Board](https://wipeboard.net/api) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), removes duplicates and displays estimates in Windows local time. Each feed is capped at 100 listings, so coverage varies. The directory refreshes every five minutes while the browser is visible. During outages, recent listings stay available for up to 15 minutes. Search text stays local. WipeRush checks saved game and query ports against Steam and Rust. When a saved directory estimate expires, the app looks up the public server name returned by Rust on Wipe Board and checks the address. If no server schedule is available, the dashboard shows Unknown and labels the monthly force estimate separately. Auto-arm can still watch for the monthly force wipe.

## Save a server from Rust

With WipeRush 2.4.2 or later running, start joining a new server in Rust. Open WipeRush from the tray if needed. Choose **Add server** to save the detected address or **Not now** to dismiss it. The prompt appears when Rust starts connecting, even if the join later fails. Your current selection stays in place.

## Updates

- **Version 2.4.0 and later** checks at startup and every six hours. Choose **Check for updates** to check sooner. Review the release notes, download the update and choose **Restart to update** when ready. Save edits and disarm the selected server first.
- **Version 2.3 and earlier** needs one manual update. Quit the old tray app and replace WipeRush.exe with the copy from the latest ZIP.

The updater verifies the signed release manifest and the downloaded executable. The Windows executable itself is not Authenticode-signed. The JSON manifest and checksum files are for verification. You only need the Windows ZIP for a fresh installation.

## Local data

Standalone releases keep your saved servers, settings and logs in `%LOCALAPPDATA%\RustWipeAutoConnect`. Updating the executable leaves this folder in place. WipeRush reads local Rust connection logs, queries game servers and contacts Steam, Wipe Board and GitHub. Optional Quick Join stores a local image mask of the calibrated server row and moves the mouse to click it.

This repository hosts Windows releases. The source archives GitHub generates from this repository do not contain the app.
