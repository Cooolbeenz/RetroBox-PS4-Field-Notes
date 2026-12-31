# Linux is reachable but the TV says “No signal”

**First check whether Linux is alive.** On our PS4 Pro, we sometimes had a working Linux session while the TV reported no signal. We also had failed boots. A blue or white light alone could not reliably tell us which situation we were in.

## What we tested

We tested one PS4 Pro with a Sony BRAVIA TV at 1080p and 60 Hz. The console used HDMI 2, HDMI 1 was unused and the menu drew directly to the framebuffer. The preserved system ran kernel 7.1.7, build 63. Boot diagnostics for that build identified a Belize-family southbridge. The exact revision remains uncertain. Earlier observations span several builds. We have not compared a second TV or console.

## Start with the least disruptive check

1. Give the system time to start. On one successful run the TV switch took about 90 seconds from launch. An early failed connection was inconclusive.
2. If you already have a working Linux shell, check the current boot and connector state with the read-only commands below. If you cannot confirm Linux is running, investigate boot and network readiness separately.
3. If the TV is available, switch to an unused input, wait about five seconds and return to the console input. Substitute your own input numbers. Stop if the image returns.
4. On later runs we sometimes needed one more step. After returning to the console input, our Linux display helper cycled display power management (DPMS) off and on. This briefly interrupts video. Only use a tested display control for your own graphics stack with a way to recover remotely. The helper is specific to our build and is not included here.
5. Confirm the menu is visible, responds to input and stays visible. Only then test audio. A successful TV command or a connected HDMI report alone does not prove there is a picture.

```sh
uptime
uname -r
for port in /sys/class/drm/card*-*/status; do
    [ -r "$port" ] || continue
    printf '%s  ' "$port"
    cat "$port"
done
```

## What changed between tests

| Observation | What we learned |
| --- | --- |
| A physical HDMI reconnect restored the picture during early testing. | At least some black screens were recoverable without rebooting Linux. |
| The TV input switch alone worked on some boots and failed on others. | Record both the action and the visible result. |
| Returning to HDMI 2 and then running Linux DPMS restored the picture repeatedly. | This became our preferred order. We have not proved that both steps are necessary on every setup. |
| The TV’s REST requests still returned HTTP 404 after a TV restart. Sony’s [IRCC-IP](https://pro-bravia.sony.net/remote-display-control/ircc-ip/) input commands succeeded, then DPMS restored the picture. | The previous service skipped DPMS when its input command failed. Why the REST route stopped responding is unknown. |

## For people reproducing the automation

The systemd service requests network readiness, switches the TV away and back, then runs the display helper only after the input script succeeds. A failed return can leave the TV on the spare input, so keep the remote handy. Make automation opt-in and avoid switching a shared TV unexpectedly.

On a RetroBox system with these units installed, check the effective service including overrides and the current boot log locally.

```sh
systemctl cat bravia-hdmi-reconnect.service
systemctl is-active ps4-fbmenu.service
journalctl -b -u bravia-hdmi-reconnect.service --no-pager
```

Before sharing observations, remove addresses, keys, names and device identifiers. A useful report includes console revision, kernel build, TV model, display mode, time to Linux readiness, actions in order and whether the picture stayed up. Include failures as well as successes.
