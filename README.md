# TV Home

I used Claude Code to turn a cluttered TV home screen into a launcher built around the apps I use. I wanted an Apple TV–inspired layout that felt quick with the remote.

![TV Home running on the TV with its aerial wallpaper, app dock, and Game Day card](docs/tv-home-after.png)

## How I built it

I started by disabling unused preinstalled apps and services. Then I put my go-to apps in the dock and tested each round of changes on the TV. I added animated backgrounds, a screensaver that can pull from a shared photo album, and a Game Day dashboard for schedules and scores.

Testing with the remote caught a performance issue. The wallpaper was forcing the whole launcher to redraw while it sat idle. I moved the video to its own rendering surface. In one test on the TV, navigation frame time went from about 26 ms to 19 ms.

## Try your own version

This starter includes the [theme](theme/config.json), [setup and rollback instructions](SETUP.md), and the [Claude Code prompt](CLAUDE-PROMPT.md). Start with the dock and layout, then use the prompt to plan any features you want to add to your own TV.
