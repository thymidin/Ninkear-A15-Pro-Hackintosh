# v1.2 – Faster Wi-Fi at boot, trackpad after Linux, BTLEAdvFixup 0.9.9

### Changes since v1.1
- **Wi-Fi connects about 60 s sooner after boot (Tahoe).** ForbiddenItlwm-Tahoe is a custom build of 0.7.0-beta.1 with the boot/wake scan fix from [laobamac/itlwm PR #44](https://github.com/laobamac/itlwm/pull/44) (by deeveedee-git), ported to ForbiddenItlwm. See [retropineaple/ForbiddenItlwm#130](https://github.com/retropineaple/ForbiddenItlwm/issues/130).
- **Trackpad works after rebooting from Linux.** Custom VoodooI2C (master) + VoodooI2CHID build that turns the Precision Touchpad's Surface/Button switches back on and sets Latency Mode to normal at start. Linux turns them off at shutdown, and before this the trackpad stayed dead in macOS until Windows was booted. See [VoodooI2C#597](https://github.com/VoodooI2C/VoodooI2C/issues/597).
- **BTLEAdvFixup 0.9.9** for Tahoe (Sequoia stays on 0.9.8). Known open issue: [ForbiddenItlwm#133](https://github.com/retropineaple/ForbiddenItlwm/issues/133) (possible full wake at night after a Bluetooth stack restart); go back to 0.9.8 if you hit it.
- **NootedRed** updated (steve12311 fork, 0.9.0 build).
- README: new [Custom builds](https://github.com/thymidin/Ninkear-A15-Pro-Hackintosh#custom-builds) section, tip to hide the extra GRUB entry after a Debian update.

### Reminder
- Generate your own SMBIOS before booting (`PlatformInfo` is zeroed).
- Recommended power settings: `sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0`
