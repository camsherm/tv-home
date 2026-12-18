# TV Home

A starter theme and Claude Code workflow for customizing the home screen on a compatible Android TV or Google TV device. The theme adds a six-column layout, a translucent dock, and a muted background. You can add your own wallpaper or photo screensaver.

## Get started

1. Check your model in the [Clean Your TV device guide](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/README.md#supported-tvs). Install its launcher using the [setup instructions](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/README.md#doing-it-by-hand). Keep the [restore guide](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/docs/restore.md) handy.
2. Put the `tv-home` folder next to your Clean Your TV checkout. You can add a landscape `theme/wallpaper.jpg` or edit [theme/config.json](theme/config.json) to change the grid and colors.
3. From the Clean Your TV checkout on macOS or Linux, export the `TV_HOST` you used during setup and run the command below. The [upstream theme guide](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/themes/README.md) covers Windows and other options.

   ```sh
   tools/theme.sh ../tv-home/theme
   ```

4. Check navigation with your remote and open an app to verify that the Home button brings you back. Run `tools/theme.sh --reset` to return to the launcher's default theme, or reapply your previous theme from its folder.

The theme settings were checked against the linked upstream revision. An on-device test of this starter configuration is pending.

## Customize it

- Paste the [starter prompt](CLAUDE-PROMPT.md) into Claude Code and use it to plan your changes one feature at a time.
- Follow the [Photo screensaver add-on guide](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/addons/photo-screensaver/README.md) to display your own photos and short clips.

This project uses Clean Your TV by Gathin and contributors. The upstream launcher is available under its [MIT license](https://github.com/Gathin23/cleanyourtv/blob/c8568fd4e41bbf9504ca1763273d8a218d657a83/LICENSE).
