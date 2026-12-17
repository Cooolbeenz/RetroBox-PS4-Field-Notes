# Native game launch options

RetroBox now offers two ways to play selected PlayStation and Nintendo 64 games. Look for the **NATIVE** badge in list or cover view. Select a game to see its launch options.

| Game | First highlighted choice | Native test result |
| --- | --- | --- |
| Crash Bandicoot (USA) | Play Native | Fullscreen, normal colours, clear sound and analogue movement. SHARE + OPTIONS returned to the menu. |
| Alien Resurrection (USA) | Play Original | Native gameplay worked well. The title screen had corrupted artwork and missing menu text. The X prompt still started the game. |

**Play Original** uses SwanStation for PlayStation games and the N64 emulator for Mario Kart 64. **Play Native** runs the corresponding native game. Each version has its own saves. Switching versions can make a save appear missing.

To skip the prompt, tick **Remember my choice** before launching. Press **L1** or **N** on the highlighted game to reopen the choices. To restore the prompt, clear the tick and launch once. Each game remembers its own setting.

## PlayStation tests

On one PS4 Pro, the menu launched Alien Resurrection through Cage and Wayland with the DualSense detected. The first build took longer than a normal game launch. The launcher can reuse a prepared build. The native version remains experimental.

The Alien disc we tested had a Mode 1 track label, but its sector headers and boot data indicated Mode 2. Correcting the temporary cue sheet allowed the native launcher to recognise SLUS-00633. The original CHD stayed unchanged. Do not apply this correction indiscriminately to other discs.

We tested saving, changing and clearing preferences separately from gameplay. Simulated launches checked both choices for both titles and the emulator route for an unrelated PS1 game. Live testing of every route and save persistence across reboots remains outstanding.

## Mario Kart 64 · three-player split-screen

[Harbour Masters’ SpaghettiKart 1.0.0](https://github.com/HarbourMasters/SpaghettiKart/releases/tag/1.0.0) ran a three-player race on one PS4 Pro under Linux. We tested a DualSense, a wireless USB pad and the left half of a DOYOKY ClassicRGB. The two additional players used digital steering. Four-player racing and reconnects after a cold boot remain unverified.

The USB pad occasionally stopped responding at character select. Swapping player slots moved the fault with the pad. Its receiver exposed two joystick interfaces. With both open and continuously read, all three players could drive. This is a workaround observed on one receiver. The cause is still unknown.

SpaghettiKart takes a different approach to player assignment from our emulator setup. See the [upstream controller discussion](https://github.com/HarbourMasters/SpaghettiKart/issues/436). We used a local input bridge for the extra players. RetroBox now offers the native port alongside the original N64 emulator. The menu launch and the three-player race were tested separately.

## Credits

- [Matteo842 and contributors](https://github.com/Matteo842/CrashBandicoot-Launcher) for Crash Bandicoot Launcher 2.9 and the upstream projects credited there.
- [Heromachine and contributors](https://github.com/Heromachine/AlienResurrection-Recompilation) for Alien Resurrection Recompilation 0.3.0 and the RecompOne fork used by the port.
- [MAME contributors](https://www.mamedev.org/) for chdman, [SwanStation contributors](https://github.com/libretro/swanstation) for emulation, and [Cage contributors](https://github.com/cage-kiosk/cage) for the Wayland compositor.

RetroBox provides the menu, per-game choices and session integration. This document includes no game files or generated game code.
