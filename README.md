# <sub><img src="assets/app-icon.png" width="30" height="30" align="top" alt=""></sub>&nbsp;SSH Music

Play your music offline on Windows, Linux and Android. Import files on your PC, organize them into playlists, and use your own SSH server to sync them to your phone or Android car stereo. You can also use SSH Music on a single device without a server.

[Download and install](#download-and-install) · [Android](#android) · [Sync your library](#sync-your-library) · [Privacy](PRIVACY.md) · [License](LICENSE.md)

![Windows player with playlists, track actions and an audio visualization](assets/desktop-screenshot.png)

*These screenshots use English labels and a demo library. Version 0.2.17 has a Russian interface. The demo tracks are not included.*

## Download and install

Open **Releases** on this repository, select **SSH Music 0.2.17**, and expand **Assets**. Choose the package for your device. The automatically generated repository archives contain documentation and screenshots only.

| Device | Download | Installation |
| --- | --- | --- |
| Windows x64 | `SSH-Music-0.2.17-Windows-x64.zip` | Extract the entire ZIP into a folder and run `ssh_music.exe`. Keep the accompanying folders and DLLs together. |
| Linux x64 | `SSH-Music-0.2.17-Linux-x64.AppImage` | Make the AppImage executable and run it. See [Linux](#linux) for dependencies. |
| Android 6.0 or later | `SSH-Music-0.2.17-Android-armv7-arm64-x64.apk` | Open the APK in Files and follow the installation prompts. The same APK supports ARMv7, ARM64 and x86-64. |

## Start listening

1. Select **Добавить файлы** on Windows or Linux, or tap **+** on Android. Choose MP3, AAC, M4A, WAV, FLAC, WebM, Opus or Ogg files. Playback depends on the codecs available on your device.
2. Select a track to start playback. Open **Текущий плейлист** to see what comes next. On narrow screens, tap **⋮** for track actions.
3. To save a clip, choose the scissors icon, **Экспорт фрагмента**. Adjust the start and end, preview the selection and optionally fade either end. Export creates a separate 320 kbps MP3.

SSH Music remembers the last track, playlist and playback position on each device. To open the player paused, turn off **Автовоспроизведение при запуске** in **Настройки**.

## Android

<table>
<tr>
<td width="30%" valign="top"><img src="assets/android-portrait.png" alt="Android portrait library with playback controls"></td>
<td width="70%" valign="top">
<img src="assets/android-landscape.png" alt="Android landscape player at 1024 by 600 with wide playback buttons">

**Landscape controls**

Rotate the device with a track loaded to open the car player. Swipe left for the next track or right for the previous one. Swipe up or down over the title or visualization to change the effect. Tap the library icon at the top left to browse music.

**Portrait controls**

Tap the speaker to mute or restore the volume. Playback controls are also available in the Android notification area. Turn them off under **Настройки → Плеер в уведомлениях**.
</td>
</tr>
</table>

## Windows

- Use the mouse wheel over the volume control. Click the speaker to mute.
- Switch to compact mode or pin the player above other windows. Closing the window sends the player to the tray. Press **Ctrl+Q** to quit.
- Paste a YouTube link into the search field to import audio you have permission to download. For a video in a playlist, choose one video or the playlist. The activity log shows progress and lets you stop the import.

## Linux

Install GTK 3, GStreamer with plugins for your audio formats, and libsecret. Saving SFTP credentials requires a Secret Service provider such as GNOME Keyring. NetworkManager and D-Bus provide connectivity updates.

From the download folder, run the following commands.

```sh
chmod +x SSH-Music-0.2.17-Linux-x64.AppImage
./SSH-Music-0.2.17-Linux-x64.AppImage
```

If FUSE is unavailable, start the AppImage with `--appimage-extract-and-run`.

## Sync your library

1. On your SSH server, choose a dedicated folder where your SFTP account can read, write, rename and delete files. Start with an empty folder.
2. Open **Настройки → Подключение SFTP**. Enter the host, port, username and absolute folder path. Verify the SSH host key fingerprint with the server administrator. Sign in with a password or SSH private key.
3. Keep a separate backup of the library encryption key. Use the same server folder and library key on your other devices.
4. Run sync and open the activity log to check progress. Once the audio has downloaded, you can listen offline. Automatic sync is enabled by default.

**Before emptying the trash**, check what you want to keep. Permanent deletions sync to the server and other devices. Back up the complete server folder and keep the encryption key separately. The server stores encrypted audio, but track and playlist titles are readable in the sync journal.

## Release terms

This repository distributes packaged builds. See the [software license](LICENSE.md) for redistribution terms and the [privacy policy](PRIVACY.md) for details about local storage, SFTP and optional YouTube imports.
