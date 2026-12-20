# Trigger Zero Releases

Public release binaries and signed manifests for Trigger Zero.

This repository does not contain source code, dedicated-server binaries, private signing keys, player credentials, or authorization stores. Downloading the client does not grant authorization to join the game server.

## Recommended Windows install

https://github.com/rSyther/TriggerZero-Releases/releases/download/launcher-0.3.3/TriggerZeroSetup.exe

SHA-256 of `TriggerZeroSetup.exe` version **0.3.3.0**:

```text
d99a2de98feef2bf9ae8932fbe28e09ff058f5b5234345dcc86ce7d8ac08bfda
```

On Windows:

```powershell
Get-FileHash -Algorithm SHA256 .\TriggerZeroSetup.exe
```

Run `TriggerZeroSetup.exe`. Administrator permission is not required. Then start **Trigger Zero** and choose **Install Game**. Each player enters only the 32-character player id and 43-character credential the owner sent them. The player id is not the display name.

The setup installs launcher **0.3.3** only. It does not download the game and does not grant permission to join.

## Recovery zip

The portable zip stays available for recovery:

https://github.com/rSyther/TriggerZero-Releases/releases/download/launcher-0.3.3/TriggerZeroLauncher-0.3.3.zip

SHA-256 of `TriggerZeroLauncher-0.3.3.zip`:

```text
dcb38e8eae4b0456c5d65948c47a49291e451ab773f455157d26001314efb1b1
```

## Signed updates and Windows signing

Launcher and game updates are verified with Trigger Zero signed manifests and SHA-256 hashes. That is separate from Windows Authenticode signing. `TriggerZeroSetup.exe` and the launcher are not Authenticode-signed. Windows SmartScreen may warn. Keep SmartScreen and antivirus enabled.

Existing launcher **0.3.2** can apply launcher **0.3.3** from the GitHub Releases listing. Existing launcher **0.3.0** or **0.3.1** cannot leave the listing-feed update modal through Settings. Close the launcher, set the launcher release source to `https://github.com/rSyther/TriggerZero-Releases/releases/download/launcher-0.3.3/launcher-manifest.json`, restart, and choose **UPDATE NOW**. Launcher **0.3.3** then restores `https://github.com/rSyther/TriggerZero-Releases/releases`.

Game tag: `game-4c.0.1`. Current launcher tag: `launcher-0.3.3`. Launchers **0.3.2**, **0.3.1**, and **0.3.0** remain at `launcher-0.3.2`, `launcher-0.3.1`, and `launcher-0.3.0` for rollback. The launcher discovers later signed releases from `https://github.com/rSyther/TriggerZero-Releases/releases`. Do not use `releases/latest` as the game file URL.

Home players may need LAN address `192.168.0.9`. Other players use `triggerzero.tplinkdns.com`. UDP port **7777**.