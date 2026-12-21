# Hardware validation

Results cover one Pixel 3 EVT1.1 with Nura edge, Plasma Mobile and the patched
7.1.0-rc1-sdm845 kernel.

| Function | Result | Evidence or limitation |
| --- | --- | --- |
| Installed boot | Partial | Encrypted unlock reached Plasma. One extra restart during testing remains unexplained. |
| Storage | Pass | Full userdata measured under Linux; encrypted root grew to about 108 GiB usable. |
| Display | Partial | Visible 1080 × 2160 output. DSI PLL startup error remains. |
| Touch awake | Partial | Taps and swipes work after binding. Older parser discards some motion events. |
| Touch after suspend | Fail | I2C DMA error on wake. Driver rebind restores input. |
| Power/wake | Partial | Power wakes display; touch fails afterward. |
| Volume buttons | Input pass | Press and release events captured for both buttons. |
| Speaker audio | Fail | No ALSA card; lower amplifier fails to respond. |
| Wi-Fi | Pass | DNS, HTTPS, toggle/reconnect and reboot reconnect tested. |
| Bluetooth mouse | Pass | Basilisk X paired, moved pointer and reconnected after power cycle and suspend. |
| Charging | Partial | Wall charging raised reported capacity. PC power detected. Gauges disagree at low input current. |
| USB SSH | Pass | Password and public-key login tested. |
| CLI tools | Pass | Git, Python, Neovim and tmux executed successfully. |
| Cellular, camera, microphone, GPS, NFC, OTG, external display | Untested | Icons do not establish functional support. |

## Compiled experiments awaiting phone tests

Apply experiments after the baseline kernel patch.

- touch-event-and-resume.patch corrects the event-byte mask, enables only
  multitouch scanning and restores scan state after a system-resume reset.
- evt-shared-amplifier-reset.patch uses the shared GPIO 75 reset and GPIO 40
  interrupt from Google's EVT overlay for the lower amplifier.

Neither candidate has completed on-device validation. Existing CS35L36 code
supports a shared reset line, but audible playback still needs testing.

Sources include the [FTS5 review discussion](https://lists.openwall.net/linux-kernel/2026/09/25/2211)
and [Google's EVT audio configuration](https://android.googlesource.com/kernel/msm/+/android-msm-bluecross-4.9-pie-dr1-release/arch/arm64/boot/dts/google/sdm845-b1c1-proto-evt-audio.dtsi).

## Next tests

Temporarily boot the candidate. Test light/firm taps, long press, slow/fast
swipes and edge gestures. Repeat suspend/wake three times, checking touch,
mouse and USB recovery. Confirm both amplifiers probe and ALSA registers a
card before testing low-volume channel playback. Stop for distortion or
unusual heat. Repeat an installed boot after accepting a change.

## Later application audit

Inventory every visible desktop launcher and record package/version, launch,
basic task, touch/keyboard usability, save/reopen where applicable, network
where applicable, and exit/relaunch. Mark passes, failures and skipped tests
explicitly. Process startup alone is insufficient.

## Later benchmark pass

Record kernel, clock/power settings, charge, charger state and temperatures.
Use repeatable bounded runs for single/multicore CPU work, memory bandwidth,
graphics, disposable-file storage I/O and network throughput. Monitor
throttling and temperature during short sustained runs. Avoid raw storage
writes and cryptanalytic workloads. Stop for suspicious battery readings or
temperature. Publish measured results and commands only after testing.
