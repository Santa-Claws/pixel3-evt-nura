# Development and recovery

Keep images, original partition copies, keys, identifiers and logs in a private
workspace. This repository contains source changes and sanitized documents.

## Before writing

Confirm one intended fastboot target, product blueline, hardware revision,
unlock state, slot, battery, checksum and expanded image size. Recheck after
reboots. The tested unit uses slot A.

Preserve verified original boot and DTBO copies before experimenting. They
are not a full firmware backup. Retail recovery compatibility is unverified.

## Temporary tests

Build Image.gz and the EVT DTB using the pinned recipe and config. Append the
DTB to the compressed kernel and package it with the existing matching Nura
ramdisk and filesystem UUIDs. Verified boot parameters are header version 1,
base 0, pagesize 4096, kernel offset 0x8000, ramdisk offset 0x01000000, second
offset 0x00f00000 and tags offset 0x100.

Verify board ID 0x00020a05 and that the complete image fits the measured 64 MiB
boot partition. Use fastboot with an explicitly selected device and its boot
command to test the image temporarily. The temporary kernel can still mount
and alter the installed filesystem. Retain the installed image as fallback.

The working installation wrote a sparse combined image to userdata, verified
it by temporary boot, then wrote its matching kernel to boot_a. The original
DTBO stayed in place. Do not erase it or modify bootloader/radio partitions
to imitate retail guides. The prototype writer wraps above 4 GiB expanded
size; filesystem growth under native Linux is a separate operation.

## Return to fastboot

Hold Volume Down and Power until Fastboot Mode appears, then release both.
Reconnect USB if the PC does not enumerate the phone. Software bootloader
reboots have intermittently lost the host connection.

## Credentials

The daily account is pixel with sudo privileges. Development credentials
are temporary local choices. Replace the account password and disk passphrase
at final handoff. Verify the new disk passphrase and SSH key login.

Never publish password values, LUKS header backups, shadow files, private
keys or credential-bearing images. The common USB endpoint is
pixel@172.16.42.1. Verify its host key locally and install only a trusted
workstation's public key.
