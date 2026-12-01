# Ninkear A15 Pro Hackintosh (OpenCore)

OpenCore EFI for the **Ninkear A15 Pro** (AMD Ryzen 5 5500U, Radeon Vega 7 iGPU), running **macOS Sequoia (15)** and **macOS Tahoe (26)** from the same EFI.

> The EFI is anonymized: you **must** generate your own SMBIOS before booting (see [SMBIOS](#smbios)).

## Hardware

| Component | Model | Driver |
|---|---|---|
| CPU | AMD Ryzen 5 5500U (Zen 2, 6C/12T) | AMD Vanilla kernel patches, AMDRyzenCPUPowerManagement, SMCAMDProcessor, ForgedInvariant |
| iGPU | Radeon Vega 7 (Lucienne) | NootedRed (steve12311 fork) |
| Audio | Realtek codec | AppleALC `layout-id 8` (Sequoia) + SimpleHDA (Tahoe) |
| Wi-Fi | Intel AX210 (replaces the stock Realtek RTL8852BE, see below) | ForbiddenItlwm 0.7.0-beta.1 (AirportItlwm-based, with AWDL); custom Tahoe build, see [Custom builds](#custom-builds) |
| Bluetooth | Intel AX210 | IntelBluetoothFirmware + BlueToolFixup + BTLEAdvFixup (0.9.9 Tahoe, 0.9.8 Sequoia) |
| Trackpad | I2C HID | VoodooI2C + VoodooI2CHID (custom build, see [Custom builds](#custom-builds)) |
| Keyboard | PS/2 | VoodooPS2Controller + BrightnessKeys |
| NVMe | — | NVMeFix |
| Card reader | — | Works out of the box |
| Battery / EC | — | ECEnabler + SMCBatteryManager |

SMBIOS: `MacBookPro16,2`.

**Wi-Fi card swap:** the laptop ships with a Realtek RTL8852BE (M.2 2230), which has no AirportItlwm-style driver with native Wi-Fi menu or AirDrop support. It was replaced with an Intel AX210 (same M.2 2230 E-key form factor). This EFI is built for the AX210; with the stock Realtek card, Wi-Fi and Bluetooth will not work as-is.

If you keep the stock RTL8852BE, look at **[FranciumOS-org/AirPort_RTW89](https://github.com/FranciumOS-org/AirPort_RTW89)**, a port of the Linux rtw89 driver that shows the card in the native Wi-Fi menu. It is still a preview: it needs the legacy Wi-Fi stack loaded by OpenCore (IOSkywalkFamily, IO80211FamilyLegacy and AMFIPass, from OpenCore Legacy Patcher) and `SecureBootModel = Disabled`, and AirDrop/Continuity support depends on the version. Remove the ForbiddenItlwm, BTLEAdvFixup and IntelBluetoothFirmware entries if you go that way, and follow that project's README for the kext order and Bluetooth.

For AirDrop and Handoff with the RTL8852BE, the fork **[Skensy/AirPort_RTW89](https://github.com/Skensy/AirPort_RTW89)** adds AWDL support and reports AirDrop both ways and Handoff working on an RTL8852BE under macOS Tahoe 26.7.3 (it ships BroadTek.kext for the Bluetooth side). Not tested on this machine.

## What works

- [x] macOS Sequoia 15 and macOS Tahoe 26 (tested on 26.7.3), same EFI
- [x] iGPU acceleration, brightness control
- [x] Audio (speakers, headphones)
- [x] Wi-Fi (native Wi-Fi menu, `en0`)
- [x] Bluetooth
- [x] Trackpad gestures, keyboard, brightness keys
- [x] Battery status
- [x] CPU power management and sensors (with RyzenStatus, see [Post-install](#post-install))
- [x] Sleep (S3) with `hibernatemode 0` (`SSDT-GPRW` + `GPRW to XPRW` rename to stop instant wake)
- [ ] Hibernation (`hibernatemode 25`, or `3` with standby): does not resume, see [Sleep and hibernation](#sleep-and-hibernation)
- [x] Card reader
- [x] Dual boot with Linux (OpenLinuxBoot + ext4 driver), including the trackpad after rebooting from Linux (see [Custom builds](#custom-builds))
- [ ] AirDrop: not tested (no compatible device to test with)

## How the dual Sequoia/Tahoe setup works

Kexts that ship different builds per macOS version are loaded with `MinKernel`/`MaxKernel`:

| Kext | Sequoia (Darwin 24) | Tahoe (Darwin 25) |
|---|---|---|
| ForbiddenItlwm | `ForbiddenItlwm-Sequoia.kext` (24.0.0–24.99.99) | `ForbiddenItlwm-Tahoe.kext` (25.0.0–25.99.99) |
| BTLEAdvFixup | `BTLEAdvFixup-Sequoia.kext` (24.0.0–24.99.99) | `BTLEAdvFixup-Tahoe.kext` (25.0.0–25.99.99) |
| SimpleHDA | not loaded | loaded (`MinKernel 25.0.0`) |

So you can update from Sequoia to Tahoe without touching the EFI.

## Boot arguments

```
-v keepsyms=1 itlwm_he=1 -NRedDisplayFix -NRedVideoFix -btleadv -itlawdlamsdurx -itlawdlamsdutx -itlwmwpa3 -amdpnopchk -amdcppcactive shda-lang=en
```

| Argument | Purpose |
|---|---|
| `-v keepsyms=1` | Verbose boot and symbolicated panics (remove `-v` once everything works) |
| `-NRedDisplayFix -NRedVideoFix` | NootedRed fixes for the display and video decoding |
| `itlwm_he=1 -itlawdlamsdurx -itlawdlamsdutx -itlwmwpa3` | ForbiddenItlwm: 802.11ax, AWDL A-MSDU, WPA3 |
| `-btleadv` | Enables BTLEAdvFixup (Bluetooth LE advertising for Continuity/AirDrop) |
| `-amdpnopchk -amdcppcactive` | AMDRyzenCPUPowerManagement: skip the P-state check, CPPC active mode |
| `shda-lang=en` | SimpleHDA output name language (otherwise it falls back to Chinese when `prev-lang:kbd` is empty). Use `fr`, `de`, etc. for your language |

## Important notes

### Kext order

`BlueToolFixup` → `BTLEAdvFixup` → `NootedRed` must stay in this order: BTLEAdvFixup and NootedRed both hook the same APFS function (`_apfs_vnop_verify`), and an earlier 0.9.9 build panicked here when NootedRed hooked it first ([retropineaple/ForbiddenItlwm#121](https://github.com/retropineaple/ForbiddenItlwm/issues/121)). The Tahoe build of BTLEAdvFixup 0.9.9 shipped here boots fine in this order with the included NootedRed. The Sequoia build is still 0.9.8.

Open issue with BTLEAdvFixup 0.9.9: [retropineaple/ForbiddenItlwm#133](https://github.com/retropineaple/ForbiddenItlwm/issues/133) (bluetoothd restarting its stack during a dark wake, which then fully wakes the Mac). If you see unexpected wakes at night, go back to 0.9.8.

### SimpleHDA (Tahoe)

SimpleHDA needs `Kernel > Quirks > DisableLinkeditJettison = True`, Lilu ≥ 1.7.1, AppleALC and `layout-id 8` (all already set).

### Updating macOS

- Remove `-btleadv` before a macOS update (as recommended by the BTLEAdvFixup docs), then put it back.
- If the incremental update fails with "Preparing the update failed", let System Settings download the **full installer** and install from it. That is what worked here for the Sequoia → Tahoe upgrade.

### Sleep and hibernation

Normal sleep (S3) works. **Hibernation does not**: after `hibernatemode 25` (or `3` once standby kicks in), the laptop powers back on into a fresh boot instead of restoring the session, and either reboots after the OpenCore picker or hangs during the kernel boot.

What was tried without success on macOS Tahoe 26.7.3:

- `Misc > Boot > HibernateMode` = `NVRAM` and `Auto`, with `HibernateSkipsPicker`
- `Booter > Quirks > DiscardHibernateMap` = `True`
- `RebuildAppleMemoryMap` = `False` + `EnableWriteUnprotector` = `True` (the combination used by another 5500U + NootedRed EFI on Sonoma)
- HibernationFixup

So hibernation is disabled in this EFI (`HibernateMode` = `None`, no HibernationFixup). Set macOS so that it never tries to hibernate:

```
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0
sudo rm -f /var/vm/sleepimage
```

Trade-off: if the battery runs out completely during sleep, the open session is lost (which is what would happen anyway, since resume does not work).

### NVRAM

`bluetoothExternalDongleFailed` and `bluetoothInternalControllerInfo` are in `NVRAM > Delete` so that a stale "dongle failed" flag cannot disable Bluetooth after a bad boot.

If you dual boot Windows, avoid **Reset NVRAM** from the OpenCore picker: on this machine Windows then reports the Hello PIN as no longer available and it has to be recreated (sign in with your Microsoft account password, then Settings > Accounts > Sign-in options). To clear a single variable, use `sudo nvram -d <name>` in macOS or `NVRAM > Delete` in `config.plist` instead.

## SMBIOS

`PlatformInfo > Generic` is zeroed. Before the first boot:

1. Run [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and generate a `MacBookPro16,2`.
2. Fill in `SystemSerialNumber`, `MLB` and `SystemUUID`.
3. Set `ROM` to the MAC address of your Wi-Fi card (6 bytes, without separators).
4. Check the serial is **not** valid on [checkcoverage.apple.com](https://checkcoverage.apple.com) ("unable to check coverage" is what you want).

`MacBookPro16,2` is a T2 model: `SecureBootModel` is `Disabled` and RestrictEvents uses `revpatch=sbvmm,cpuname` so macOS updates are still offered.

## BIOS settings

- Disable Secure Boot
- Set UMA Frame Buffer to the highest value available (if exposed)

## Post-install

- **[RyzenStatus](https://github.com/DrogaBox/ryzenstatus-utils)** (DrogaBox): menu bar app for AMD Hackintoshes (CPU power profiles, EPP, temperatures, fans, system monitor). The `AMDRyzenCPUPowerManagement.kext` (3.42.0) and `SMCAMDProcessor.kext` in this EFI are the builds that go with it, so the app works out of the box. Download the `.dmg` from the [releases](https://github.com/DrogaBox/ryzenstatus-utils/releases) and drag it to Applications.
- **AMDCCDScheduler.kext** (0.3.0, same author) is a Lilu plugin that hooks the XNU scheduler (`choose_starting_pset`) so each process's threads stay on the same core complex, i.e. on the same L3 cache. macOS was written for Intel CPUs with one shared L3 and spreads threads freely; on Ryzen, threads of one app landing on different core complexes lose cache locality. The 5500U has two core complexes, each with its own L3, so keeping a process on one of them avoids cross-complex cache traffic. It only installs on the macOS builds it knows (it checks the kernel bytes first) and stays inactive otherwise, so it is safe to leave in place. Check its state with:
  ```
  sysctl debug.ccd_state debug.ccd_mode debug.ccd_stat
  ```
  `ccd_state = 1` means installed; `3` means your macOS build is not supported yet. Boot with `-ccdoff` to disable it.
- Once everything works: remove `-v` from boot-args, and optionally set `Misc > Boot > ShowPicker` to `False`.
- **Debian/Ubuntu**: a GRUB update reinstalls `EFI/debian/` and OpenCore then shows an extra GRUB entry next to the OpenLinuxBoot one. To hide it (still reachable with Space), from Linux: `echo -n Auxiliary | sudo tee /boot/efi/EFI/debian/.contentVisibility`

## Custom builds

Three kexts in this EFI are built from source with fixes that are not in a release yet:

- **ForbiddenItlwm (Tahoe build)**: 0.7.0-beta.1 plus a port of the boot/wake part of [laobamac/itlwm PR #44](https://github.com/laobamac/itlwm/pull/44) (by deeveedee-git, [laobamac/itlwm#46](https://github.com/laobamac/itlwm/issues/46)). The driver reports itself available as soon as the firmware starts, and Wi-Fi scans sent while the firmware starts or restarts are held and run when it is ready, instead of being refused. Without it, Wi-Fi took about 60 s longer to connect after boot ([retropineaple/ForbiddenItlwm#130](https://github.com/retropineaple/ForbiddenItlwm/issues/130)). The Sequoia build is the stock 0.7.0-beta.1.
- **VoodooI2C / VoodooI2CHID**: VoodooI2C master (3e30404) with VoodooI2CHID patched to turn the Precision Touchpad's Surface and Button switches back on and set Latency Mode to normal when it starts, as Windows does. Since 2025, Linux turns these off at every shutdown and the touchpad keeps them while powered, so after a reboot from Linux the trackpad was dead in macOS until Windows was booted. Upstream: [VoodooI2C/VoodooI2C#597](https://github.com/VoodooI2C/VoodooI2C/issues/597), [VoodooI2CHID#82](https://github.com/VoodooI2C/VoodooI2CHID/pull/82) (switches, merged) and [VoodooI2CHID#86](https://github.com/VoodooI2C/VoodooI2CHID/pull/86) (latency).

## Credits

- [Acidanthera](https://github.com/acidanthera): [OpenCore](https://github.com/acidanthera/OpenCorePkg), [Lilu](https://github.com/acidanthera/Lilu), [VirtualSMC](https://github.com/acidanthera/VirtualSMC), [AppleALC](https://github.com/acidanthera/AppleALC), [RestrictEvents](https://github.com/acidanthera/RestrictEvents), [NVMeFix](https://github.com/acidanthera/NVMeFix), [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys), [VoodooPS2](https://github.com/acidanthera/VoodooPS2), [BlueToolFixup (BrcmPatchRAM)](https://github.com/acidanthera/BrcmPatchRAM)
- [steve12311/NootedRed](https://github.com/steve12311/NootedRed): the NootedRed fork used here, based on [ChefKissInc/NootedRed](https://github.com/ChefKissInc/NootedRed)
- [ChefKissInc/ForgedInvariant](https://github.com/ChefKissInc/ForgedInvariant)
- [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm): ForbiddenItlwm and BTLEAdvFixup, based on [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm) and laobamac's AirportItlwm for Tahoe
- [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA)
- [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware)
- [DrogaBox/ryzenstatus-utils](https://github.com/DrogaBox/ryzenstatus-utils): AMDRyzenCPUPowerManagement, SMCAMDProcessor and AMDCCDScheduler builds, based on [trulyspinach/SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor)
- [AMD OS X](https://github.com/AMD-OSX/AMD_Vanilla): AMD Vanilla kernel patches
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)
- [1Revenger1/ECEnabler](https://github.com/1Revenger1/ECEnabler)
- [Carnations Botanica](https://github.com/Carnations-Botanica): iBridged
- [corpnewt](https://github.com/corpnewt): USBMap, GenSMBIOS, SSDTTime
- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)

Kexts are redistributed under their own licenses; all are unmodified except the custom builds listed above. See each project for its terms (NootedRed and ForgedInvariant use ChefKiss's non-commercial license).
