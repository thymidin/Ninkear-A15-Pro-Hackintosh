# v1.1 – Sleep fix, hibernation disabled

### Changes since v1.0
- **Hibernation disabled**: HibernationFixup removed, `Misc > Boot > HibernateMode` set to `None`. Hibernation (`hibernatemode 25`, or `3` with standby) does not resume on this machine; several OpenCore settings were tried without success (details in the [README](https://github.com/thymidin/Ninkear-A15-Pro-Hackintosh#sleep-and-hibernation)).
- **Sleep (S3) works.** Recommended power settings after install:
  ```
  sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0
  sudo rm -f /var/vm/sleepimage
  ```
- README: note about **Reset NVRAM** on dual boot with Windows (the Windows Hello PIN has to be recreated afterwards).

Everything else is unchanged from v1.0 (macOS Sequoia 15 + Tahoe 26, NootedRed steve12311 fork, ForbiddenItlwm 0.7.0-beta.1, BTLEAdvFixup 0.9.8, SimpleHDA on Tahoe).

**Before booting:** the SMBIOS is zeroed, generate your own `MacBookPro16,2` with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).

Download: `Ninkear-A15-Pro-EFI-v1.1.zip` below (the full `EFI` folder).
