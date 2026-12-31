<p align="center">
  <img src="docs/images/retroboy.png" width="640" alt="RetroBoy runs across a neon grid beneath the RetroBox logo at sunset">
</p>

# RetroBox for PS4 Linux · Technical Preview 1.0

Pick up a DualSense, find a game and play from the sofa. **SHARE + OPTIONS** brings you back home.

RetroBox started with a PS4 Pro, a TV and a green-tinted Linux desktop. Today the menu draws straight to the framebuffer. Games that need a window get their own fullscreen session, then hand the TV back to RetroBox.

**[Game compatibility](COMPATIBILITY.md) · [Native games](NATIVE-GAMES.md) · [Roadmap](ROADMAP.md) · [Credits](CREDITS.md)**

> **Technical Preview 1.0** documents our work on one PS4 Pro. This repository contains field notes and artwork. The working build remains private, and there’s no installer or game download. RetroBox 1.0 is a planned software release.

## From the sofa

- **Find a game.** Browse by console, press Triangle to search with the on-screen keyboard or let Shuffle pick for you.
- **Keep a shortlist.** Press Square to save a favourite, or open Recent to relaunch a game you played recently.
- **Choose how to play.** Selected PlayStation games and Mario Kart 64 offer both Original and Native. Each route keeps its own saves. If a save appears to be missing, check which route you used last.

## Meet RetroBoy

Leave the menu idle for 20 seconds and the original score takes over. Each track has its own animated scene, timed to the music. Watch for RetroBoy on the rooftops and again when the boss arrives.

| Home | Coast Run |
| --- | --- |
| ![Console browser and home tiles](docs/images/home.png) | ![A sports car follows the coast at sunset](docs/images/coast-run.png) |
| **Coin Rush** | **Starfall** |
| ![RetroBoy collects coins above a neon skyline](docs/images/coin-rush.png) | ![A spaceship weaves through asteroids](docs/images/starfall.png) |
| **Ember Vault** | **Crownfall** |
| ![RetroBoy leaps over spikes in a torchlit dungeon](docs/images/ember-vault.png) | ![RetroBoy faces a crowned winged boss](docs/images/crownfall.png) |

## Field guide

If the picture disappears or the sound cuts out, start with our [HDMI recovery notes](HDMI.md) and [audio troubleshooting guide](AUDIO.md). The results below come from one PS4 Pro.

## First native game test · Crash Bandicoot

We tested the original US PlayStation release (SCUS-94900) using [Matteo842’s Crash Bandicoot Launcher 2.9](https://github.com/Matteo842/CrashBandicoot-Launcher/releases/tag/2.9). The launcher prepared the game locally from a user-supplied CHD. The test used the individual Linux x64 launcher, without the RecompLauncher catalogue app.

| Test on one PS4 Pro | Result |
| --- | --- |
| Xorg with the AMDGPU driver | 1280×720 window on a 1920×1080 output. Green tint persisted after exit and a display power cycle. Reboot restored colour. |
| Cage 0.3.1 and wlroots 0.20.2 | Fullscreen 1920×1080 output at 60 Hz, normal colours, clean HDMI sound, smooth play and working DualSense analogue input. |
| Five-minute session timeout | The menu returned with normal colours. Cage reported a shutdown assertion when the timer stopped the whole group. |

The refresh rate describes the TV signal. No sustained frame-rate measurement was taken. These tests do not isolate which component caused the colour issue.

## What didn’t work

- **Green picture.** Changing gamma had little effect. The tint survived a return to the menu. We now keep the framebuffer menu active between games and use a temporary Wayland session for native play.
- **Silent TV.** A connected HDMI output sometimes coincided with a blank TV. Confirm a visible picture before treating a silent tone as an audio failure.
- **Slow fights.** Virtua Fighter 4 played menu audio but lost sound in fights. A busy emulator thread and falling frame rates made performance worth investigating. The cause remains open.

## Share a result

If you’ve tested a similar setup, [open a report](https://github.com/Cooolbeenz/RetroBox-PS4-Field-Notes/issues/new/choose) with the console model, Linux build, game revision, software versions, scene and what you saw and heard. Include what failed. Please leave out raw logs, personal details, network addresses, game files and saves.

See [how to contribute](CONTRIBUTING.md) for an example and a privacy checklist.

## Credits and scope

- [Matteo842 and contributors](https://github.com/Matteo842/CrashBandicoot-Launcher#thanks) built the launcher on RecompOne. Their credits include wurlyfox (c1), ManDude (goocdump), the CHDSharp authors, testers and other contributors. See the upstream acknowledgements and third-party notices. Naughty Dog created the original game.
- [Cage](https://github.com/cage-kiosk/cage), [wlroots](https://gitlab.freedesktop.org/wlroots/wlroots), [seatd](https://git.sr.ht/~kennylevinsen/seatd), [Wayland](https://wayland.freedesktop.org/), [Mesa](https://www.mesa3d.org/) and [ALSA](https://www.alsa-project.org/) provide the graphics, session and audio infrastructure.
- [rtyker and PS4 Linux Baikal contributors](https://github.com/rtyker/ps4-linux-baikal), [Linux](https://kernel.org/), [Arch Linux](https://archlinux.org/) and [systemd](https://systemd.io/) underpin this test setup.
- [Libretro and SwanStation contributors](https://github.com/libretro/swanstation) provide the emulated PS1 route.

RetroBox contributed the session integration, fallback and testing described here. No game data, generated game code, BIOS, saves, third-party binaries or installation image are included. See the [full acknowledgements](CREDITS.md).

---

Made with ❤️ and questionable amounts of tea.
