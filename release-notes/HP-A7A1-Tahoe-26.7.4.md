# HP A7A1 NootedGreen rebuild for Tahoe 26.7.4

This release packages the HP 250 G10 NootedGreen Kext rebuild that the owner tested on the separate OCTEST EFI with macOS Tahoe 26.7.4 (build 25G424).

## Confirmed on the reference laptop

- Normal boot using OCTEST
- Intel Iris Xe Metal acceleration
- Built-in HDMI external display output
- Speaker output
- Internal microphone

The matching macOS-side graphics stack was installed from the running 25G424 system before the successful boot. The macOS graphics stack is shared by all EFI boot choices. Replacing the EFI Kext alone does not install or restore those system-side components.

This is a rebuilt distribution of the existing HP driver source/profile, not a new HDMI implementation. Results apply to the reference HP 250 G10 (Core i5-1334U, GPU 8086:A7A1 rev 04, subsystem 103C:8B34) and the tested monitor/setup. Other macOS builds, laptop variants, and display modes need separate testing. An absent build-number gate is not a compatibility guarantee.

## Artifact

`NootedGreen-HP-A7A1-Tahoe-26.7.4.kext.zip` contains the tested `NootedGreen.kext` bundle, source license, and this note. Executable SHA-256:

`61911ceaf3caedf56a1b804ba2130f36b5f3777ec16fc37c6e92333234fbd110`

Kext UUID: `4835B3CE-D42B-3686-B45C-E825C94A24C1`.
