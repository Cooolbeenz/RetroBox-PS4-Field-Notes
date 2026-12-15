# Credits and sources

These acknowledgements cover the current field notes. The people and projects below have not been asked to endorse RetroBox.

| Project | Contribution |
| --- | --- |
| [rtyker and contributors to PS4 Linux Baikal](https://github.com/rtyker/ps4-linux-baikal) | The kernel and distribution work we built on, including the documented 1080p HDMI reconnect behaviour. See the project’s [release notes and contributor credits](https://github.com/rtyker/ps4-linux-baikal/blob/HEAD/RELEASE_NOTES.md). |
| [PS4 Linux Loader contributors](https://github.com/ps4-linux/ps4-linux-loader) | Work on the handoff to Linux that made testing on the console possible. |
| [DionKill and PS4 Linux Tutorial contributors](https://github.com/DionKill/ps4-linux-tutorial) | The troubleshooting reference linked in the guide, including other causes of a missing picture. |
| [Linux kernel contributors](https://www.kernel.org/), [systemd contributors](https://systemd.io/) and [Arch Linux contributors](https://archlinux.org/) | The operating system, display interfaces, service management and diagnostic tools behind the tests. |

## What we observed

The HDMI notes report the order of operations that restored the picture on one setup and cases where the input switch alone failed. The underlying drivers, display power controls and television interfaces came from others. We have not established a universal fix.

## Native sessions and emulation

See the [native game credits](NATIVE-GAMES.md#credits) for Matteo842, Heromachine, RecompOne and the projects behind each port. The [session credits](README.md#credits-and-scope) cover the Linux graphics and audio stack.

Our [compatibility tests](COMPATIBILITY.md) also rely on the work of [Mednafen](https://mednafen.github.io/), [Libretro](https://www.libretro.com/), [SwanStation](https://github.com/libretro/swanstation), [Dolphin](https://dolphin-emu.org/), [Yabause](https://yabause.org/) and [PCSX2](https://pcsx2.net/) contributors, including those who maintain the LRPS2 core.

## Scope of this preview

The seven images show the RetroBox interface and screensaver artwork. Game titles identify tests. This preview contains no game screenshots, recordings, game data, BIOS files, third-party binaries or RetroBox runtime. A software release would need its own component inventory, licence review and source references.
