# Afterlife Bridge V1.0.1
**Developer: Afterlife Team**

## Requirements

- SCUM dedicated server.
- Compatible UE4SS installation.
- SFTP or direct server file access.
- Permission to install server-side mods.
- Configured elevated administrator.

## Installation

1. Stop your SCUM server.
2. Back up your existing server saves and mod configuration.
3. Connect to your server through SFTP.
4. Navigate to `SCUM/Binaries/Win64/Mods/`.
5. Upload the included `AfterlifeBridge` folder.
6. Open the existing `mods.txt` file.
7. Add the following entry:

   `AfterlifeBridgeStandalone : 1`

8. Save the file.
9. Configure the authorized administrator using the included Bridge configuration instructions.
10. Start your server.
11. Verify that Afterlife Bridge loads successfully in the UE4SS logs.

## Connecting the Editor

Enter your server's SFTP credentials in Afterlife Player Editor.

Set the remote Bridge path to:

`/SCUM/Binaries/Win64/Mods/AfterlifeBridge`

Adjust the path if required by your hosting provider.

Connect, select an online player and click Refresh Player.

## Important Information

- Live assignments require a configured online administrator.
- No SSA Bridge, WhalleyBot or RCON is required.
- No direct database editing is performed.
- Existing player saves must not be replaced.
- Initial Bridge installation requires a server restart.
- Compatible Editor-only updates do not require a server restart.

## Uninstallation

1. Stop the server.
2. Remove the AfterlifeBridgeStandalone entry from mods.txt.
3. Remove the AfterlifeBridgeStandalone folder.
4. Restart the server.

Do not remove UE4SS if other installed mods depend on it.

© 2026 Afterlife Team.
