# Trigger Zero Releases

Public release binaries and signed manifests for Trigger Zero.

This repository does not contain source code, dedicated-server binaries, private signing keys, player credentials, or authorization stores. Downloading the client does not grant authorization to join the game server.

## Launcher download

https://github.com/rSyther/TriggerZero-Releases/releases/download/launcher-0.3.1/TriggerZeroLauncher-0.3.1.zip

SHA-256 of `TriggerZeroLauncher-0.3.1.zip`:

```text
a7719eb6fb8d4b921f09cd97542163f000609bc3a1bdaedac74b17aeb473ca35
```

On Windows:

```powershell
Get-FileHash -Algorithm SHA256 .\TriggerZeroLauncher-0.3.1.zip
```

Extract the zip and run `TriggerZeroLauncher.exe`. Then choose **Install Game**. Each player enters only the 32-character player id and 43-character credential the owner sent them. The player id is not the display name.

Game tag: `game-4c.0.1`. Current launcher tag: `launcher-0.3.1`. Launcher **0.3.0** remains at `launcher-0.3.0` for rollback. The launcher discovers later signed releases from `https://github.com/rSyther/TriggerZero-Releases/releases`. Do not use `releases/latest` as the game file URL.

Home players may need LAN address `192.168.0.9`. Other players use `triggerzero.tplinkdns.com`. UDP port **7777**.
