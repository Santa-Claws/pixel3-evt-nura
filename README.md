# Pixel 3 EVT Nura port

This is a Nura (formerly postmarketOS) port for the Google Pixel 3 `blueline`
EVT1.1 prototype whose stock boot flow selects B1 EVT board ID `0x00020a05`.
The existing Pixel 3 package selects a later DVT overlay. Confirm the board ID
on any other prototype before using these changes.

The EVT patch keeps the existing ARM64 SDM845 kernel and Pixel 3 package. It
selects an EVT device tree and uses Google's EVT1 panel startup sequence, with
the picture parameter set generated from the active display encoder settings.
It also builds in the touchscreen, charger, fuel gauge and probe dependencies.
The temporary images booted with the original slot A DTBO in place.

On one EVT1.1 unit, a temporary mainline image verified a USB serial console,
UFS enumeration, display output at 1080 × 2160, touchscreen events and battery
charging with a wall adapter. The display driver logged a PLL lock error during
startup despite visible output. The full encrypted Nura image also reached
userspace in a temporary boot with the disk unlocked over USB. SSH login and
Plasma Mobile service startup worked. Normal on-screen unlock, Wi-Fi,
Bluetooth, suspend, and GPU acceleration still need validation.

## Reproduce the build

Start with these revisions. The pmaports checkout should be on `main` for the
edge channel.

| Repository | Revision | Patch |
| --- | --- | --- |
| [Nura pmaports](https://gitlab.nura.eco/nura/pmaports) | `3c52674578f49b49beeabb2cd729bfd293d15ff3` | [pmaports-pixel3-evt.patch](patches/pmaports-pixel3-evt.patch) |
| [pmbootstrap](https://gitlab.nura.eco/nura/pmbootstrap) | `6ef6546f9980993a1d0a7cda73497760c9cf60a0` | [pmbootstrap-nura-evt.patch](patches/pmbootstrap-nura-evt.patch) |

Apply each patch with `git apply` in its respective repository. The pmbootstrap
patch recognizes the official Nura pmaports URL and enables the smaller
image geometry needed by the prototype fastboot writer.

Run pmbootstrap as a normal user with an isolated config, work directory and
the patched pmaports path. Initialize for `edge`, `google`, `blueline`,
and `plasma-mobile`. Use the official HTTPS Nura package mirrors and choose
your own login password and disk encryption passphrase in the terminal.

```sh
pmbootstrap build --arch aarch64 linux-postmarketos-qcom-sdm845 device-google-blueline
pmbootstrap -B 256 install --fde
pmbootstrap export --no-install /path/to/private/export
```

Use the same pmbootstrap config and work directory for each command. Verify
that the generated boot image has an appended DTB with ID `0x00020a05`.

The prototype bootloader on the test unit truncates the fastboot
`partition-size:userdata` response to 32 bits. Linux measured the full
partition size as 120,376,504,320 bytes with 4,096-byte logical sectors.

**Do not flash an image with an expanded size of 4 GiB or more on this
bootloader.** Fastboot reported success writing a 4.5 GiB sparse image, but
readback showed a block from above 4 GiB had wrapped and overwritten the LUKS
header at the corresponding lower offset. The patched build using `-B 256`
produced a 4,194,304,000-byte expanded image, and device readback verified the
LUKS header and keyslot data after flashing. Always check the expanded size
rather than the sparse file size. Retail Android recovery images are not
verified on this prototype.

The panel sequence is derived from [Google's downstream EVT device
tree](https://android.googlesource.com/kernel/msm/+/android-msm-bluecross-4.9-pie-dr1-release/arch/arm64/boot/dts/google/sdm845-b1-evt1-panel.dtsi).
The kernel and pmbootstrap patches follow the licenses of the code they modify.

## Status and operation

See [hardware validation and planned app/benchmark tests](docs/VALIDATION.md)
and [development and recovery notes](docs/OPERATIONS.md).
The experiments directory contains compiled candidates awaiting phone tests.
The patches directory describes the installed baseline. Keep build artifacts
and device backups in a private workspace.
