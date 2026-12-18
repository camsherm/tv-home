# Set up TV Home

The starter theme runs on compatible Android TV and Google TV devices with the Clean Your TV launcher installed. Clean Your TV is an open-source launcher by Gathin and contributors. Use its [official setup guide](https://cleanyour.tv/) to confirm your model, set up device debugging, and install the launcher. Have its rollback steps ready before switching the device’s default Home app.

## Apply the theme

On macOS or Linux, open a terminal in the parent folder of your launcher checkout. Clone this starter as a sibling folder.

```sh
git clone https://github.com/camsherm/tv-home.git
```

Open your launcher checkout and apply the theme with the same device address and debugging connection that worked during launcher setup. If the launcher setup used paired ADB, keep its `TV_ADB_BINARY` setting and use the connection port in `TV_HOST`.

```sh
export TV_HOST='YOUR_DEVICE_ADDRESS'
tools/theme.sh ../tv-home/theme
```

On Windows PowerShell, use `.\tools\theme.ps1 -TvHost 'YOUR_DEVICE_ADDRESS' ..\tv-home\theme` from the launcher checkout.

Use the remote to move between tiles, launch an app, return to Home, and open Settings. Edit [theme/config.json](theme/config.json) to change the layout or colors. You can also put your own `wallpaper.jpg` in `theme/` and apply the theme again.

The starter settings were checked against the launcher’s theme format. This exact starter configuration still needs an on-device install test.

## Undo

From the launcher checkout, run `tools/theme.sh --reset` on macOS or Linux, or `.\tools\theme.ps1 -TvHost 'YOUR_DEVICE_ADDRESS' -Reset` in PowerShell, to return to the launcher’s default theme. Reapply your previous theme folder if you want its original colors and wallpaper back. To restore the device’s original Home app, follow the rollback instructions from launcher setup.
