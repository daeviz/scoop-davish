# scoop-davish

[Scoop](https://scoop.sh) bucket for [Davish](https://github.com/2hjaito/davish), an SSH client with an OS-like desktop for managing Linux servers.

```powershell
scoop bucket add davish https://github.com/daeviz/scoop-davish
scoop install davish
```

Davish needs the WebView2 runtime (part of Windows 11; the setup `.exe` on the releases page installs it on Windows 10). Windows SmartScreen may warn about an unknown publisher until the builds are signed.

`bucket/davish.json` is written by the release workflow of Davish; do not edit it by hand.
