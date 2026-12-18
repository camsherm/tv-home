# TV Home

A starter theme and Claude Code workflow for customizing a TV home screen. The theme sets a six-column layout, a translucent dock, and a muted background. You can add your own wallpaper or photo screensaver.

![Illustration of the TV Home starter layout with six generic app tiles](docs/starter-preview.png)

*Layout illustration with sample tiles.*

## Quick start

You’ll need a compatible **Android TV or Google TV** device that allows a third-party launcher. Check your model and firmware in the [upstream device guide](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/README.md#supported-tvs). A TV with Roku built in can display the launcher from a separate compatible device over HDMI. The launcher runs on that device.

Clone both repositories into the same parent folder on macOS or Linux.

```sh
git clone https://github.com/camsherm/tv-home.git
git clone https://github.com/Gathin23/cleanyourtv.git clean-your-tv
git -C clean-your-tv checkout --detach c8568fd4e41bbf9504ca1763273d8a218d657a83
```

Follow the [upstream launcher setup](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/README.md#doing-it-by-hand) to install Clean Your TV on your device. Use the [paired ADB guide](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/tools/native-adb.md) if your device offers a wireless debugging pairing code. Keep the [restore guide](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/docs/restore.md) handy.

From the same parent folder, run the following. Replace `YOUR_DEVICE_ADDRESS` with the `TV_HOST` value you used during setup. Keep `TV_ADB_BINARY` exported if you used a paired connection.

```sh
cd clean-your-tv
export TV_HOST='YOUR_DEVICE_ADDRESS'
tools/theme.sh ../tv-home/theme
```

Try moving between tiles, opening an app, and pressing Home. To reset the theme from `clean-your-tv`, run `tools/theme.sh --reset`. Use the restore guide above to return to your device’s stock launcher. For PowerShell instructions, see the [upstream theme guide](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/themes/README.md).

The theme settings were checked against the linked upstream revision. An on-device test of this starter configuration is pending.

## Customize it

- Edit [theme/config.json](theme/config.json) to change the layout or colors. Optionally add a landscape `theme/wallpaper.jpg` for your own device.
- Paste the [starter prompt](CLAUDE-PROMPT.md) into Claude Code and use it to plan your changes one feature at a time.
- Follow the [Photo screensaver add-on guide](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/addons/photo-screensaver/README.md) to display your own photos and short clips.

This project uses Clean Your TV by Gathin and contributors. The upstream launcher is available under its [MIT license](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/LICENSE).
