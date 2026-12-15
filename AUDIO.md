# HDMI audio drops on PS4 Linux

## Reproduce the symptom

First [confirm a stable picture](HDMI.md). Keep volume low when testing a silent output. On this system, Linux could report a connected output while the TV had no signal.

1. Compare a sustained tone, an idle game and active gameplay. Record the selected device, negotiated format and time of each audible gap. Allow for reaction time when marking gaps.
2. Check whether the application produces samples, whether playback keeps pace and whether sound reaches the speakers. These are three separate observations.
3. Repeat after a cold boot. A single audible test did not establish that the requested sample rate reached the hardware unchanged.

## What helped on this build

The same interruption occurred with tones before we installed Mednafen. During one Mega Drive session we heard roughly one-second gaps 15–35 seconds apart. A larger requested buffer and the HDA position adjustment did not reliably eliminate them.

On our 1080p setup the working configuration combined stereo 44.1 kHz output and a custom HDMI audio clock correction. The audio service runs after the TV reconnect service and checks for a build-specific AMDGPU parameter. The menu reapplies the correction before opening its mixer when the service is active. Sonic then played cleanly during our listening test. We did not establish universal clock values or test other display modes.

On a system that already has these RetroBox services, inspect them locally with these read-only checks.

```sh
systemctl is-active retrobox-audio.service ps4-fbmenu.service
systemctl cat retrobox-audio.service
journalctl -b -u retrobox-audio.service --no-pager
```

Keep raw logs private. The custom clock helper and kernel changes are outside this snapshot.

## When the symptom is different

- **Music missing from a disc game** — Check disc track layout and compare with a known complete copy. An absent track and an intermittent HDMI dropout call for different tests.
- **Audio lost when the action starts** — Compare idle and active frame times and the busiest CPU thread. Saturn and PS2 tests showed slowdowns even when lighter games sounded fine.

See [credits](CREDITS.md) and the [compatibility table](COMPATIBILITY.md).
