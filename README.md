# Trigger Zero Releases

Public release binaries and signed manifests for Trigger Zero.

This repository does not contain source code, dedicated-server binaries, private signing keys, player credentials, or authorization stores. Downloading the client does not grant authorization to join the game server.

## Launcher download

https://github.com/rSyther/TriggerZero-Releases/releases/download/launcher-0.3.0/TriggerZeroLauncher-0.3.0.zip

SHA-256 of `TriggerZeroLauncher-0.3.0.zip`:

```text
d883127f298b347771f0e493176191c9b305f086ce867de5fbab4af82601074f
```

On Windows:

```powershell
Get-FileHash -Algorithm SHA256 .\TriggerZeroLauncher-0.3.0.zip
```

Extract the zip and run `TriggerZeroLauncher.exe`. Then choose **Install Game**. Each player enters only the player id and credential the owner sent them.

Game tag: `game-4c.0.1`. Launcher tag: `launcher-0.3.0`. The launcher discovers later signed releases from `https://github.com/rSyther/TriggerZero-Releases/releases`. Do not use `releases/latest` as the game file URL.

Home players may need LAN address `192.168.0.9`. Other players use `triggerzero.tplinkdns.com`. UDP port **7777**.
