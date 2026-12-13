# Pixel Now Playing Archive

Copy your Pixel's Now Playing history to an offline Android app. You can search, filter, favorite and export songs from multiple phones. Google’s Now Playing database stays separate.

The exporter uses Android Debug Bridge (ADB) to scroll through History on the source Pixel. It reads what's on screen, so changes to Google's layout can break the export.

## Build and install

You'll need Windows 10 or later, PowerShell and Python 3.10 or newer. Setup downloads a local JDK, Android SDK and Gradle. Enable USB debugging on each phone and authorize the computer when prompted.

Connect the destination phone, then run these commands from the repo root.

```powershell
.\setup-toolchain.ps1
.\build.ps1 -Variant Release
.\install.ps1 -SkipJsonCopy
```

If several phones are connected, run `adb devices` and pass the destination phone’s ADB serial to `-Serial`. You can also install `releases\NowPlayingArchive-Release.apk` manually.

## Export history from a Pixel

Connect the source Pixel, unlock it and open **Now Playing → History** in portrait orientation. Run

```powershell
.\export-history.ps1 -Output .\archive\my-phone.json
```

Leave the phone unlocked and untouched during the export. The script keeps the screen awake over USB and restores the previous setting when it finishes.

The exporter saves progress after every page. **Wait for “Reached the bottom” before treating the export as complete.** An interrupted run or a run stopped by `-MaxScrolls` can leave a usable but partial JSON file with `"complete": false`. Review any warnings at the end of the run.

Without `-Output`, files go in `archive/` with a timestamp. The JSON includes the source phone’s ADB serial and model as well as the songs and timestamps. Keep it private. The CSV beside it is for spreadsheets. The app imports JSON only.

To use Python directly, run

```powershell
python .\export_now_playing.py --help
python .\export_now_playing.py `
    --serial YOUR_SOURCE_SERIAL `
    --output .\archive\my-phone.json
```

## Import history

Connect the destination phone and run

```powershell
.\install.ps1 -Json .\archive\my-phone.json
```

Without `-Json` the installer picks the most recently modified JSON file in `archive/`, which could be an incomplete export. Use `-SkipJsonCopy` to install just the app.

In the app, open **Settings → Import history** and select the file in `Download/NowPlayingArchive/`. You can also copy a JSON file to the phone yourself. Importing a second time merges records with the same timestamp, title and artist. A matching song marked as a favorite in the file becomes a favorite in the app.

Use **Export combined history** to save the merged archive before clearing it. The app has no network permission and uses placeholder album art.

## Distribution

The app includes UI assets recovered from Google's APK for personal use. Review their licenses before redistributing it.
