# NootedGreen for Intel Iris Xe on Raptor Lake-U (8086:A7A1)

This HP 250 G10 port adds accelerated internal graphics and direct HDMI support for the Core i5-1334U configuration. HDMI was first confirmed on Tahoe 26.7.2 (25G332), then re-confirmed after a rebuild on Tahoe 26.7.4 (25G424). On 3 December 2026 the owner confirmed normal boot on the separate OCTEST EFI with Metal acceleration, HDMI output, speaker output, and internal microphone working.

## macOS build compatibility

The macOS build matters because this setup relies on a matching system-side graphics stack as well as the EFI Kext. On Tahoe 26.7.4 (25G424), acceleration initially failed after the OS update. After restoring/rebuilding and installing the matching local graphics stack, then installing this rebuilt Kext on OCTEST, the owner confirmed Metal, HDMI, speakers, and microphone working. The private Apple-origin graphics payload is not included in this repository. An EFI-only update is insufficient, and removing an exact build-number check does not guarantee compatibility with future or different macOS builds. Test each update on a separate EFI with a recovery path.

The rebuilt binary is available in the [Tahoe 26.7.4 rebuild release](https://github.com/tarekwasfy01/NootedGreen-for-Intel-Iris-Xe-on-Raptor-Lake-U-8086-A7A1-/releases/tag/hp-a7a1-26.7.4-rebuild-2026-12-03). This is a tested rebuild of the existing HP profile, not a new HDMI code change. See [release notes](release-notes/HP-A7A1-Tahoe-26.7.4.md).

## Tested hardware

| Component | Reference |
| --- | --- |
| GPU | Intel 8086:A7A1 rev 04, HP 103C:8B34, 80 EUs |
| Internal panel | 1920 × 1080 eDP |
| HDMI | Built-in socket, DDI B, Combo PHY B, GMBUS pin 2 |
| External mode | ASUS VX228, 1920 × 1080 at 60 Hz, RGB 8-bit SDR |

The verified sequence was to boot with HDMI disconnected and plug in the monitor at the desktop. HDMI audio, USB-C video, higher pixel clocks, cold boot with HDMI attached and external-display sleep/wake remain unverified.

## What changed

The HP profile selects the GPU topology and handles the 60 MiB of firmware-reserved graphics memory. The HDMI code reads the monitor EDID over GMBUS, limits the external modeset and PLL routing to the measured HP path, requests the display power domains for pipe B and checks for frame progress. In v31 the external display showed a desktop with rainbow bands and black areas in white windows. The v32 build applies the legacy gamma mode to the admitted external pipe. Higher-resolution modes need separate validation.

## Internal display brightness

The reference HP 250 G10 reports a substantially brighter internal panel with NootedGreen's XE-BLR PWM scaling enabled by `-ngreenxefix` and the HP-tested `ngreenblmax=17741` value. The filter preserves the panel's hardware PWM period and scales Apple's brightness duty to that period; `-ngreennoblr` disables the rescaling. This setting is specific to the tested panel and firmware, so other displays should measure their own PWM values instead of copying it blindly.

Brightness keys are handled separately by the matching EFI's `BrightnessKeys.kext` and ACPI `PNLF` device. The owner confirmed F2/F3 and a much brighter panel on this HP. These key mappings are part of the EFI configuration, not standalone NootedGreen functionality.

The driver implementation is in [NootedGreen](NootedGreen), with HDMI helpers in [HPHDMI](NootedGreen/HPHDMI). The HP modifications build on the [dssoftx X1 Carbon port at 5098a08](https://github.com/dssoftx/Hackintosh-X1Carbon-G11-IrisXe-Tahoe/tree/5098a08c68cd03f279670027e8742488011dd245). The original driver is [sgiammori/NootedGreen](https://github.com/sgiammori/NootedGreen). The HP-specific setup, sanitized OpenCore configuration, tested binary and macOS graphics-stack instructions are in the [HP 250 G10 EFI repository](https://github.com/tarekwasfy01/HP-250-G10-OpenCore-Tahoe/tree/f411faa79122c6656967c615599e835251081ffa).

## Install the macOS graphics components

Download **HP250-Graphics-Installer-Tools-20261203.pkg** from the [HP EFI repository](https://github.com/tarekwasfy01/HP-250-G10-OpenCore-Tahoe-i5-1334U-Intel-Iris-Xe-8086-A7A1), and the matching Kext bundle from the [Tahoe 26.7.4 rebuild release](https://github.com/tarekwasfy01/NootedGreen-for-Intel-Iris-Xe-on-Raptor-Lake-U-8086-A7A1-/releases/tag/hp-a7a1-26.7.4-rebuild-2026-12-03). Verify the Developer ID Installer signature and checksum before installing the tools. The public PKG installs the packager, manifest and licenses. A working Python 3.9+ and a verified source copy of the system graphics components are required to assemble the full installer. See [installation and rollback](installer/README.md) for commands, including signing the locally built package and how to use a separate mounted source volume on a fresh installation.

## Build and test

On macOS with Xcode Command Line Tools, run the following from the repository root. The build script fetches MacKernelSDK and Lilu 1.7.2 DEBUG on first use.

```sh
zsh build-nootedgreen.sh
codesign --verify --strict build/NootedGreen.kext
```

Use the resulting bundle as `EFI/OC/Kexts/NootedGreen.kext` on a separate test EFI with the HP configuration and matching system-side drivers. Keep a working boot path. Use the HDMI boot arguments from the linked HP EFI. The runtime marker for this revision is `hp-hdmi-v32-pipe-b-legacy-gamma`.

```sh
ioreg -lw0 | grep -E 'HPHDMITrialBuild|HPHDMIGammaB'
```

The [host-side tests](tests) cover HP policy and HDMI helpers. Run them from the repository root with a C++17 compiler:

```sh
(
  set -e
  testdir=$(mktemp -d)
  trap 'rm -rf "$testdir"' EXIT
  for source in tests/*.cpp; do
    clang++ -std=c++17 "$source" -o "$testdir/check"
    "$testdir/check"
  done
)
```

The executable in the Tahoe 26.7.4 rebuild has SHA-256 `61911ceaf3caedf56a1b804ba2130f36b5f3777ec16fc37c6e92333234fbd110` and UUID `4835B3CE-D42B-3686-B45C-E825C94A24C1`. Verify the downloaded archive against the published release checksum before installation.

## Credits and license

See [component notices and licenses](installer/Licenses) and the [NootedGreen license](LICENSE). The HP profile and HDMI v32 changes are local modifications of the dssoftx source. The original project history and component licenses are retained.
