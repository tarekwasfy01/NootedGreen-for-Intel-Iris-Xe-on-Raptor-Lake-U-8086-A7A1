# HP 250 G10 port changelog

## 3 December 2026 — Tahoe 26.7.4 rebuild confirmed

- Rebuilt NootedGreen bundle (executable SHA-256 `61911ceaf3caedf56a1b804ba2130f36b5f3777ec16fc37c6e92333234fbd110`, UUID `4835B3CE-D42B-3686-B45C-E825C94A24C1`) installed on the separate OCTEST EFI.
- Owner confirmed normal boot on macOS Tahoe 26.7.4 / 25G424 with Metal acceleration, HDMI output, speaker output and internal microphone working, using the matching macOS-side graphics stack.
- This is a rebuild of the existing HP driver profile; no new HDMI implementation is claimed. macOS build compatibility remains specific to tested combinations.


## Current tested profile

- Internal eDP brightness: owner reports a substantial improvement with the XE-BLR PWM-period scaling enabled (`-ngreenxefix`) and `ngreenblmax=17741` in the matching HP EFI. The reference panel's hardware PWM period is retained; Apple's duty value is scaled to it. `-ngreennoblr` disables this adjustment.
- Brightness keys: owner confirmed F2/F3 work using the matching EFI's `BrightnessKeys.kext` and ACPI `PNLF` device. Those pieces are EFI configuration, not standalone NootedGreen features.
- This brightness profile is specific to the tested HP 250 G10 panel and firmware. Re-measure PWM values before applying it to other machines.
