# Atrixo Scoop bucket

[yPadder](https://atrixo.github.io/yPadder/) maps your gamepad to keyboard and mouse actions. This bucket installs the portable edition for Windows x64.

## Install

You need [Scoop](https://scoop.sh/), Git and the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). If yPadder is running, right-click its system tray icon and choose **Quit**.

Run these commands in PowerShell.

```powershell
scoop bucket add atrixo https://github.com/Atrixo/scoop-bucket
scoop install atrixo/ypadder
```

Open **yPadder** from the Start menu or run `ypadder`. See the [quick start guide](https://github.com/Atrixo/yPadder/blob/main/docs/Guide.md#quick-start) to test your first mapping.

Scoop checks the ZIP against the SHA-256 hash in the manifest. The [v2.1.0 release](https://github.com/Atrixo/yPadder/releases/tag/v2.1.0) is unsigned.

## Profiles and updates

The `yPadder.portable` file next to the executable enables portable mode. Keep it in place. Scoop preserves the `Data` folder across updates, including profiles and settings. The default location is `%USERPROFILE%\scoop\persist\ypadder\Data`. The EXE and MSI editions keep their data separately in `%APPDATA%\yPadder`.

Quit yPadder from the system tray before updating.

```powershell
scoop update
scoop update ypadder
```

To uninstall while keeping your profiles, quit the app and run `scoop uninstall ypadder`.
