# SSH Music Privacy Policy

Last updated December 19, 2026

This policy applies to SSH Music for Windows, Linux and Android. You can import and play local music without creating an account or connecting to a server. You choose whether to synchronize your library with an SSH server.

## Information SSH Music handles

- **Music and playlists.** SSH Music reads files you select and keeps local copies of imported audio. It stores track titles, artists, file details, playlist membership and changes, including moves to the trash. For YouTube imports, it can also store the source video ID.
- **Playback.** The player records listens and skips and remembers your playback preferences, last track, playlist and position. Visualizations and clip previews process audio on the device.
- **Settings and connection details.** If you configure synchronization, SSH Music stores the server address, port, username, remote path, host key fingerprint, authentication details and library key using the platform's secure storage. Local settings include appearance, startup and notification preferences.
- **Activity.** Sync history can show file names, actions, timestamps and errors. The desktop import log shows the status of YouTube downloads.
- **System controls.** Track information can appear in the Windows taskbar and tray or in Android media controls, including on the lock screen depending on system settings. You can disable the Android player notification in settings.
- **Import and export.** The app reads the files you choose. It writes exported tracks and clips to the destination you select. If you use the desktop link button with an empty search field, the app reads clipboard text to look for a YouTube link.

SSH Music does not require a developer-operated account or send your library to a developer-operated sync service. The app does not sell user data or use it for advertising.

## Requests to your SSH server

When you enable sync, SSH Music connects to the server you specify over SFTP. Automatic sync can run in the background. The server can receive your IP address, SSH username, connection times, encrypted audio, library changes and playback statistics.

Audio is encrypted before upload. The sync journal contains readable metadata, including track and playlist titles. Anyone with access to that journal may be able to read those details. Downloaded audio is decrypted on your device for offline playback. Keep your library key private and store a backup separately.

If you export a connection file, it can include a private SSH key and the library encryption key. Protect the file and its password. Share them only with people who should have access to your library.

## Requests to YouTube and Google

On Windows and Linux, entering a supported YouTube URL can start an import automatically. SSH Music uses bundled tools to request video or playlist information and download audio from YouTube and related media servers. These services can receive the requested URLs, video identifiers and standard connection information such as your IP address. Their own policies apply. [Google Privacy Policy](https://policies.google.com/privacy)

## Retention and your controls

- Music remains available locally until you remove it. Moving a track to the trash allows recovery. Emptying the trash propagates permanent deletions during sync. Journal entries and independent backups may remain.
- You can stop synchronization in the activity log and change automatic sync settings. Stopping sync does not erase copies already stored on the server or other devices.
- You can disable automatic playback on startup. This setting leaves the saved position available for manual playback.
- Manage exported files, connection backups and remote server data separately. Uninstalling the app does not delete those copies.

## Contact

For questions about this policy or how SSH Music handles data, open an issue on the SSH Music repository or use the developer contact details on the download page. Do not post private keys, passwords, library keys or connection files in a public issue.
