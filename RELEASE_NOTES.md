# v1.3 – OpenCore 1.0.9, ForbiddenItlwm 0.7.0-beta.4, no more custom builds

### Changes since v1.2
- **OpenCore 1.0.9** (nightly), with its drivers and OpenShell. New `UEFI > AppleInput > SimpleTextInputEx` key added (`Disabled`, the default).
- **ForbiddenItlwm 0.7.0-beta.4** for Tahoe and Sequoia, and **BTLEAdvFixup 0.9.13** for both. The official Tahoe build replaces the v1.2 custom build.
- **VoodooI2C / VoodooI2CHID nightly** (1b660b6). The trackpad fix after a reboot from Linux is now upstream ([VoodooI2CHID#86](https://github.com/VoodooI2C/VoodooI2CHID/pull/86) merged), so the custom build is gone. Also brings a GPIO interrupt fix (VoodooI2C#595).
- **Nightly builds** of Lilu 1.7.3, VirtualSMC/SMCBatteryManager 1.3.9, AppleALC 1.9.9, NVMeFix 1.1.4, BrightnessKeys 1.0.4 and VoodooPS2 2.3.8.
- **NootedRed** updated (steve12311 fork).
- README: "Custom builds" section replaced by "Development builds".

### Reminder
- Generate your own SMBIOS before booting (`PlatformInfo` is zeroed).
- Before a macOS update, boot once without `-btleadv` and its other flags.
- Recommended power settings: `sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0`
