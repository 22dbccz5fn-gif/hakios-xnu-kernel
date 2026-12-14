# A52sxq port references

Commits below were resolved from the public GitHub API on 2026-12-12. Tracker entries are leads and their states are not independently reproduced here. License `unknown` means verify the exact files' notices before reuse.

| Role | Repository / branch | Commit | License / use |
|---|---|---|---|
| Base kernel (planned fork) | [oosexgang/hakios-xnu-kernel](https://github.com/oosexgang/hakios-xnu-kernel), `common` | `f6255b626910bede2f147b91f763af359119fd9f` | MIT for project work; APSL-2.0 for XNU extensions, see `LICENSES/` and `NOTICE.md` |
| Closest same-GPU/Soc port | [shimoku74/hakios-xnu-kernel](https://github.com/shimoku74/hakios-xnu-kernel), `main` | `63fc2b4633bac3af8e57dadab9f5a8d4cb940438` | `NOASSERTION`; reference only until files' licenses are checked |
| Same-SoC alternate port | [mateusseiboth/darwin-lisa](https://github.com/mateusseiboth/darwin-lisa), `main` | `c3ea42cf17f03350fe640a2a54668c23f04bd143` | MIT; SM7325 / Adreno 642L port reference |
| Same-SoC UEFI | [mateusseiboth/u-boot-lisa](https://github.com/mateusseiboth/u-boot-lisa), `main` | `0e4e70f59a529025a29462f5d3335ccda56f7dfc` | Unknown; boot-flow comparison |
| A52s EDK2 UEFI port | [arminask/old-edk2-a52sxq](https://github.com/arminask/old-edk2-a52sxq), `main` | `89ae4e9a56f63b158303950ec17b12a5a9c7f4db` | Unknown; [README](https://github.com/arminask/old-edk2-a52sxq/blob/89ae4e9a56f63b158303950ec17b12a5a9c7f4db/README.md) reports EFI shell/display, no UFS/SD/USB; documented boot writes a boot image with Heimdall or FastbootD |
| Shared Mu-Silicium source | [Project-Silicium/Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium), `main` | `08427148f2f344615b0106922aefdfaea6f1269c` | BSD-2-Clause; UEFI framework reference |
| A52s Android device tree | [LineageOS/android_device_samsung_a52sxq](https://github.com/LineageOS/android_device_samsung_a52sxq), `lineage-24.0` | `a0d208f69ac102caaa4c488f08419523613be636` | Unknown; hardware-description reference, do not copy binaries |
| A52s Linux kernel | [LineageOS/android_kernel_samsung_sm7325](https://github.com/LineageOS/android_kernel_samsung_sm7325), `lineage-24.0` | `9f7591664c86d438f729cf3cad888a11745a8fcf` | GPL-2.0; reference only for hardware behavior/registers unless license compatibility is reviewed |
| A52s hardware inventory | [woa-a52s/a52sxq-resources](https://github.com/woa-a52s/a52sxq-resources), `main` | `c062b092a5ad486433d2038ac44e69ee854deb76` | Unknown; inventory/reference only |
| Adreno 6xx UniXNU comparison | [RigoLigoRLC/unixnu-adreno6xx](https://github.com/RigoLigoRLC/unixnu-adreno6xx), `unixnu-sm-t733` | `86e0f1bd9afb3471b82ceac11fc062426af674a2` | MIT; distinct UniXNU driver architecture, comparative reference only |
| CPU architecture references | [Arm Cortex-A78](https://support.arm.com/compute-ip/cortex-a78), [Arm Cortex-A55](https://support.arm.com/compute-ip/cortex-a55) | Current product pages | AArch64 Armv8-A with Armv8.2-A extensions; do not infer SoC feature availability without checking MIDR/ID registers |
| Native USB boot/debug CLI | [akshaynexus/iOSPlus10](https://github.com/akshaynexus/iOSPlus10), `main` | `146e889430bab755329dde7104cc0fa002f44bfb` | MIT; `op10tool` source and Negroni USB debug reference |
| Hosted runtime, phone CLI and crates | [akshaynexus/OneiOS](https://github.com/akshaynexus/OneiOS), `main` | [`c801314e0f97ca7f1fbd4cc4446667c5462ecf19`](https://github.com/akshaynexus/OneiOS/commit/c801314e0f97ca7f1fbd4cc4446667c5462ecf19) | MIT for project code; XNU and third-party components keep their own licenses. Built `oneios-tool` here; A52s read-only baseline is under the ignored sibling `../OneiOS/out/port-baseline/`. |

## Tracker and issue references

- Device: https://hackios.appaiproxy.com/device/a52s
- A52s boot/touch/GPU claim: https://www.reddit.com/r/hackios/comments/1xhwjvl/a52s_5g_with_touch_drivers/
- A52s Bluetooth claim: https://www.reddit.com/r/hackios/comments/1xezf2n/i_got_bluetooth_working_on_a_samsung_a52s/
- POCO X5 Pro measurements cited by tracker: https://github.com/shimoku74/hakios-xnu-kernel/blob/main/docs/reference/metal-measurements.md
- Mi 11 Lite NE tracker GPU report: https://www.reddit.com/r/hackios/comments/1xuj4j3/ios_2652_rodando_num_xiaomi_11_lite_5g_ne/
- White widget / HEVC issue and OneiOS fix reference: https://github.com/akshaynexus/OneiOS/blob/main/kernel/patches/oneios-hosted/codec/README.md

## Boot logging references read

- iOSPlus10 persistent boot log: https://raw.githubusercontent.com/akshaynexus/iOSPlus10/main/patches/xnu/README-bootlog.md and `0367-negroni-bootlog.patch` (Negroni-specific userdata layout; do not apply unchanged).
- iOSPlus10 panic USB path: https://raw.githubusercontent.com/akshaynexus/iOSPlus10/main/patches/xnu/README-panic.md and `0360-negroni-panic-usb.patch` (Negroni-specific DWC3/USB code; adapt only after proving the A52s USB path).
- iOSPlus10 USB network host notes: https://raw.githubusercontent.com/akshaynexus/iOSPlus10/main/docs/usb-network.md; logger: `scripts/debug/usblog.sh`; USB patch notes: `patches/xnu/README-usb.md`.
- OneiOS hosted logs and boot flow: https://raw.githubusercontent.com/akshaynexus/OneiOS/main/tools/oneios-tool/README.md, https://raw.githubusercontent.com/akshaynexus/OneiOS/main/kernel/patches/oneios-hosted/README.md, and https://raw.githubusercontent.com/akshaynexus/OneiOS/main/docs/booter.md.

OneiOS and iOSPlus10 CLI crates are MIT per their project notices. Install the existing CLIs rather than cloning their behavior:

```sh
cargo install --git https://github.com/akshaynexus/iOSPlus10 op10tool
cargo install --git https://github.com/akshaynexus/OneiOS oneios-tool
```
