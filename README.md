# Trigger Zero Releases

Public release binaries and signed manifests for Trigger Zero.

This repository does not contain source code, dedicated-server binaries, private signing keys, player credentials, or authorization stores. Downloading the client does not grant authorization to join the game server.

## Launcher download

https://github.com/rSyther/TriggerZero-Releases/releases/download/launcher-0.3.2/TriggerZeroLauncher-0.3.2.zip

SHA-256 of `TriggerZeroLauncher-0.3.2.zip`:

```text
1d8e6404745aa83c8049be59e72e669290087622dcc140a14c7d81fbc35b6d19
```

On Windows:

```powershell
Get-FileHash -Algorithm SHA256 .\TriggerZeroLauncher-0.3.2.zip
```

Extract the zip and run `TriggerZeroLauncher.exe`. Then choose **Install Game**. Each player enters only the 32-character player id and 43-character credential the owner sent them. The player id is not the display name.

Existing launcher **0.3.0** or **0.3.1** cannot apply this update from the GitHub Releases listing. Set the launcher release source to `https://github.com/rSyther/TriggerZero-Releases/releases/download/launcher-0.3.2/launcher-manifest.json`, restart, and choose **UPDATE NOW**. Launcher **0.3.2** then restores `https://github.com/rSyther/TriggerZero-Releases/releases`.

Game tag: `game-4c.0.1`. Current launcher tag: `launcher-0.3.2`. Launchers **0.3.1** and **0.3.0** remain at `launcher-0.3.1` and `launcher-0.3.0` for rollback. The launcher discovers later signed releases from `https://github.com/rSyther/TriggerZero-Releases/releases`. Do not use `releases/latest` as the game file URL.

Home players may need LAN address `192.168.0.9`. Other players use `triggerzero.tplinkdns.com`. UDP port **7777**.
