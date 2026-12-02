# HP 250 G10 port changelog

## Current tested profile

- Internal eDP brightness: owner reports a substantial improvement with the XE-BLR PWM-period scaling enabled (`-ngreenxefix`) and `ngreenblmax=17741` in the matching HP EFI. The reference panel's hardware PWM period is retained; Apple's duty value is scaled to it. `-ngreennoblr` disables this adjustment.
- Brightness keys: owner confirmed F2/F3 work using the matching EFI's `BrightnessKeys.kext` and ACPI `PNLF` device. Those pieces are EFI configuration, not standalone NootedGreen features.
- This brightness profile is specific to the tested HP 250 G10 panel and firmware. Re-measure PWM values before applying it to other machines.
