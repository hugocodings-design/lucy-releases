# Lucy releases

Installers for **Lucy**, a local AI desktop app for Windows: chat with your own models on your own computer,
with live artifacts, pictures, music and video. This repository holds only the installers and the
`latest.json` file that Lucy reads to update itself. The code isn't here.

**Install:** download `Lucy_<version>_x64-setup.exe` from the [latest release](../../releases/latest) and run it.
From 0.6.0 on, Lucy finds new versions by itself (Models → Updates) and installs them on "Install and restart".
Each update is signed; Lucy refuses one whose signature doesn't match.

Windows SmartScreen or Defender may warn about a new version because the installer isn't code-signed.
