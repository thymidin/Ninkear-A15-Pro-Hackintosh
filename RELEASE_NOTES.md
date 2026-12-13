# v1.3.1 – RyzenStatus kexts 3.46.0, OpenCore 1.0.9 config fix

### Changes since v1.3
- **AMDRyzenCPUPowerManagement and SMCAMDProcessor 3.46.0**, **AMDCCDScheduler 0.3.1**, from RyzenStatus 1.95.8. Update the RyzenStatus app to 1.95.8 too: the app and the kexts must come from the same release.
- **config.plist**: added `PlatformInfo > Generic > DeviceColors` (empty, the default), required by OpenCore 1.0.9. Without it `ocvalidate` reports an error. v1.3 users: add this key or take this release.

Everything else is as in [v1.3](https://github.com/thymidin/Ninkear-A15-Pro-Hackintosh/releases/tag/v1.3) (OpenCore 1.0.9, ForbiddenItlwm 0.7.0-beta.4, BTLEAdvFixup 0.9.13, nightly kexts).

### Reminder
- Generate your own SMBIOS before booting (`PlatformInfo` is zeroed).
- Before a macOS update, boot once without `-btleadv` and its other flags.
- Recommended power settings: `sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0`
