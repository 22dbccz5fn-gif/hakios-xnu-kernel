# Galaxy A52s 5G (`a52sxq`) port

## Hardware facts

| Item | Current research |
|---|---|
| Models | SM-A528B / SM-A528N |
| SoC | Qualcomm Snapdragon 778G, SM7325; 1x Kryo 670 Prime (Cortex-A78 class) at 2.4 GHz, 3x Kryo 670 Gold (Cortex-A78 class) at 2.2 GHz, 4x Kryo 670 Silver (Cortex-A55 class) at 1.9 GHz; AArch64 Armv8-A cores with Armv8.2-A extensions |
| GPU | Adreno 642L; Linux hardware reference is Freedreno/MSM; tracker lists Freedreno / Turnip (`msm`) |
| RAM | 6 or 8 GB LPDDR4X |
| Storage | UFS 2.2; inventory lists KM2L9001CM-B518 |
| Display | 2400x1080, 120 Hz Super AMOLED; inventory panel `S6E3FC3_AMS646YD01_LO_FHD` |
| Touch | STMicroelectronics FingerTipS FTS556A |
| Wi-Fi / Bluetooth | Qualcomm WCN6750 |
| Audio | WCD9380 codec appears in teardown; TAS256x amplifier in device inventory |
| Modem | SM7325 integrated 5G modem; exact board/firmware handling still to be mapped |

These are public-source identifiers, not measurements from the owner's handset. The live device tree, memory map, panel wiring, UFS address, touch bus and GPIO assignments have not been collected. Do not commit a phone dump, firmware, or vendor file. The storage and panel inventory source is listed in `REFS.md`.

## Starting point and current status

Base: fork `oosexgang/hakios-xnu-kernel` from the `common` branch at `f6255b626910bede2f147b91f763af359119fd9f`. This branch is a hardware-independent XNU kernel and has the SM7325 SoC family. The latest tracker page has boot/touch/Bluetooth claims and GPU in progress, all sourced to Reddit rather than a public device repo. The Reddit porter said the A52s port repo was not yet public. Treat the known-working entries as leads and reproduce them with logs before relying on them.

Nearest ports:

- POCO X5 Pro (`redwood`, SM7325 / Adreno 642L): HackiOS native Metal path through HakiosMetal, `hakios-metal`, and HakiosGPU; tracker reports audio, boot, camera, GPU, modem, touch and Wi-Fi, with battery in progress.
- Mi 11 Lite 5G NE (`lisa`, SM7325 / Adreno 642L): HackiOS; tracker reports boot, touch, GPU, Wi-Fi, camera, battery and brightness. Reported Mesa `ir3` Metal path has black lock screen and Notification Center.
- QRD7325 reference phone: HackiOS GLES/Freedreno on Adreno 642L; tracker reports boot, GPU, touch, Wi-Fi and battery, while audio/Bluetooth remain in progress.

The A52s has an active Mu-Silicium/EDK2 UEFI port. Its own README reports that it reaches the EFI shell, with display working but UFS, SD card, and USB not working; the Mu-Silicium status also reports side buttons working and Windows/Linux boot unavailable. Its README says values may differ between its 4 GB and 8 GB RAM variants; check its current map against the exact 6 GB or 8 GB A52s configuration before building. The documented launch path is to flash a boot image with Heimdall or from FastbootD, rather than `fastboot boot`. Thus a native boot is technically plausible, but it does not meet the no-flash RAM-boot path used by the generic HackiOS guide, and image transport/storage remains unresolved. Samsung Download/Odin/Heimdall handling and exact-model unlockability need further device-specific review before any write; unlocking commonly wipes user data. No unlock or flash is part of this project setup.

### Live ADB discovery (2026-12-12)

With the owner's permission, read-only ADB confirmed model `SM-A528B`, codename `a52sxq`, root access, and 6 GB RAM; Linux reported `MemTotal: 5490628 kB`. The live device tree was converted in `/tmp`, and boot arguments plus serial/MAC-like properties were removed from the working DTS before parsing. The raw DTB was deleted after conversion; neither dump is in this repository.

On 2026-12-14, a second read-only ADB check confirmed root (`uid=0`), `ro.boot.flash.locked=0`, orange verified-boot state, dynamic partitions, and no A/B slot suffix. `/dev/block/by-name/win` exists and reports 44,090,540,032 bytes; `esp` reports 272,596,992 bytes. Only the by-name labels and block sizes were queried. Neither partition was opened, mounted, or read. Do not treat the unlocked-state property as approval to flash or reboot.

`tools/boards.py new a52sxq --soc sm7325 --dts /tmp/a52sxq-live-sanitized.dts --panel ss_dsi_panel_S6E3FC3_AMS646YD01_LO_FHD --description 'Samsung Galaxy A52s 5G SM-A528B 6GB'` generated a local board package. `tools/boards.py compare` found 50 values matching the live tree and one expected difference: the Android panel uses WLED backlight control, so this tree's `dcs` inference cannot be used with the current HakiOS DCS driver; the profile keeps software dimming. The active panel is `S6E3FC3_AMS646YD01_LO_FHD`, command mode, 1080 x 2400. The touch node is `stm,stm_ts` at I2C address `0x49` (FTS5CU56A family); existing HakiOS touch drivers do not support it. The generated SoC data includes the live CPU/PSCI, UFS, PMIC, and peripheral addresses. The first-boot feature list is empty.

The generated package lives only in the ignored `arch/arm64/boot/dts/a52sxq/` worktree directory; it is not the phone's DTB and is not committed. Clock offsets for display/GPU and the loader's RAM/IO-window/UEFI fields remain unresolved. `tools/boards.py doctor a52sxq` still reports UEFI artifacts and the framebuffer address as prerequisites before a first boot.

### Boot-chain exclusion

The phone has a `/dev/block/by-name/win` partition of about 41 GiB. Any native iOS flow must start this port's loader and XNU payload directly; it must never enumerate UEFI boot entries to select or chainload Windows, nor use Windows as a fallback. Keep that partition outside any Darwin image placement or write path. The current loader source has no EFI `LoadImage`/`StartImage` chainloader; its UFS service exposes storage to Darwin and its DSU writer is bounded to the named Android `system_gsi` extents. A52s-specific UEFI and framebuffer support are not configured, so no native image is ready to boot. Only the partition label and size metadata have been queried; the partition contents remain untouched.

### Hosted runtime baseline (2026-12-14)

The current A52s UEFI record reports display and USB host support, but no internal UFS, USB device mode, Windows boot, or Linux boot. The older A52s EDK2 port reports only an EFI shell and display; its README says UFS, SD and USB do not work. Therefore the next iOS boot target is a hosted XNU process under the rooted Android system, using OneiOS runtime code; it does not enter UEFI or the Windows partition. Keep native UEFI as a later path after the A52s firmware can load an explicitly staged iOS payload without boot-order selection.

Read-only ADB facts were collected with OneiOS `oneios-tool` built from `akshaynexus/OneiOS` `main` commit `c801314e0f97ca7f1fbd4cc4446667c5462ecf19` (MIT). Its `phone status` has no A52s host row, reports no OneOS app installed and no active session. OneiOS's structured hardware snapshot remains local and ignored at the sibling `../OneiOS/out/port-baseline/`; raw DTB, kernel config, properties and partition labels are not committed.

| Area | Live result |
|---|---|
| Android | Android 17 / API 37; One UI reports version `90000` (9.0); kernel `5.4.302-bone-machine-qgki`; rooted (`uid=0`, KernelSU SELinux context) |
| CPU | CPUs 0-3 report MIDR part `0xd05` (Cortex-A55), CPUs 4-7 `0xd41` (Cortex-A78). The feature string includes `atomics`, `lrcpc`, `fphp`, `asimdhp`; `paca`/`pacg` are absent. |
| Memory | `MemTotal` 5,490,628 kB. Two idle samples reported 2,637,736 and 2,727,228 kB `MemAvailable`. The current 2,592,653,312-byte system APFS image is about 2.42 GiB, so hosted memory fit is unproven and tight. |
| Display | DRM connector `card0-DSI-1` connected at 1080x2400, 120 Hz and 60 Hz (`cmdHS` modes); backlight node is present. |
| GPU | `Adreno642Lv1`; `/dev/kgsl-3d0`, `/dev/dri/renderD128` and `/dev/dri/card0` exist. Presence alone does not prove a OneiOS GPU backend works; start with 2D. |
| Input | Touch device `sec_touchscreen`, axes 0-4095, 10 slots. Side keys are exposed as `qpnp_pon` and `gpio-keys`; event numbers are not stable. |

OneiOS is now the primary hosted-runtime reference and must gain an A52s-specific row in both its runtime and CLI host tables before the device can select tailored defaults. Start with a conservative 2D hosted profile and a memory-budget preflight; keep app install and guest start separate from native flashing. No OneiOS app was installed and no iOS session was started during this baseline collection.

## Work sequence

1. **Hosted boot feasibility:** add an A52s row to the OneiOS runtime and CLI host tables, begin with 2D graphics and measured display/input defaults, then verify image memory demand against the live 6 GB Android host before staging a guest. Read the OneiOS source commit and host snapshot in `REFS.md` and `../OneiOS/`.
2. **Native UEFI (later):** inspect `arminask/old-edk2-a52sxq`, Mu-Silicium and HackiOS loader assumptions. The current A52s UEFI lacks UFS and USB device mode; do not enter UEFI or let it choose a boot entry. Any future native path must launch the explicit iOS payload and exclude the Windows partition. Ask before any boot image flash, unlock or wipe.
3. **Board data:** use the live host snapshot and public device-tree sources for memory map, CPU/interrupt layout, clocks, PMIC, UFS, display and USB facts. Keep unknown fields unconfigured rather than guessing.
4. **Screen and console:** use OneiOS's hosted display bridge and the measured panel/touch interfaces. Bring up guest and kernel diagnostics before enabling other hardware. Keep 2D UI as the initial proof point.
5. **Input, storage and buttons:** reuse OneiOS's host bridges where compatible. Native UFS remains out of scope until UEFI storage is supported. Do not port GPL code wholesale; use Linux sources as hardware references.
6. **GPU:** inspect OneiOS's KGSL/virtio GPU path and same-GPU HackiOS reports. Keep A52s on 2D until a tested acceleration path is implemented; add fault recovery and check black UI and memory pressure before claiming Metal.
7. **Wi-Fi and audio:** map WCN6750 firmware/interface and WCD9380/TAS256x routing, then follow the closest SM7325 port. Cellular modem support follows only after basic networking and audio paths are stable.
8. **Tracker updates:** update only after evidence-producing boots or releases, with public logs/docs. Release/progress posts are off. Images/video always require separate approval.

Risks: hosted iOS competes with Android for the A52s's 6 GB RAM; the current image size is close to idle `MemAvailable`, so measure and reduce memory demand before starting a guest. Keep the first hosted display path on 2D and preserve the return-to-Android path. Native boot would require a Samsung-specific boot-image path and may require flashing; unlocking can erase user data and affect Knox-dependent features. UEFI currently lacks UFS and USB device mode, so native image transport and durable boot logs remain unresolved. Never flash or wipe without the owner's explicit approval.

## Host build record (2026-12-12)

On macOS with Xcode 27.2 and its iPhoneOS 27.2 SDK, `kernel/build.sh -j8` completed using Apple's Mach-O tools. It produced an arm64 Mach-O development kernel at `../xnu-12377-hakios/BUILD/obj/DEVELOPMENT_ARM64_BCM2837/mach.development.bcm2837` (21,134,880 bytes; SHA-256 `b27ad446f1302c90198219da3fd6be5f502800ba2becb0f5c94307bf1e9f5ae8`). The build's board table contained only `qemu-virt` and `redmi-note-10-je`; it did not include `a52sxq`, and the binary is not yet an A52s boot image.

After the live board package was generated, a second `kernel/build.sh -j8` completed with `a52sxq`, `qemu-virt`, and `redmi-note-10-je` in its board table. The arm64 Mach-O kernel is 21,134,928 bytes, SHA-256 `4d227d14c351cbcf6635e33dca701fa11b5c49f9df8bd5ebb879c6e7b04f979e`. This is an A52s-aware XNU build, not a handset boot result. The board package used for it remains local and ignored.

`arch/arm64/boot/build.sh` completed earlier with a placeholder identity. On 2026-12-14, the iPhone 11 iOS 27.2 (`24B119`) `DeviceTree.bin` was available and the loader was rebuilt successfully (PE32+ AArch64 EFI application, 88,064 bytes, SHA-256 `7b12e7d6ea23c659c8e5f7ecf03a9595a33c4a263c0778bc4f84ea83a3581c7f`). Its identity describes Apple's iPhone `t8030` platform, not the A52s, and its generated platform table does not include `a52sxq`: this is only a generic compile artifact, not an A52s boot loader. The A52s board package intentionally remains ignored and uncommitted.

Also on 2026-12-14, local iOS 27.2 root and system images were built from the matching iPhone 11 IPSW. `root26-darwin.apfs` is 4,194,304 bytes (SHA-256 `f44db00637947a718865b99da15c0144098fe93f12ee8215f19742a7a7832e75`), `flashboot.apfs` is 4,194,304 bytes (SHA-256 `1265f860b8807d50c2317b676d782cf8b8cd093fa25f043cdc568b0e3c538c4b), and the pruned `system27-prune.apfs` is 2.4 GiB / 2,592,653,312 bytes (SHA-256 `feba309a3fb619a654ba74db7e562c7590028f128deae5947e52746aa5b875f5`). These outputs and all extracted Apple assets remain outside Git. Their successful construction is not a boot result; RAM fit and runtime compatibility on a 6 GB A52s remain unknown. No phone boot was attempted.

## Debug command

The single Rust entry point is `a52s-dev`. It delegates to `op10tool` for native USB commands and `oneios-tool` / ADB for hosted Android commands. It does not duplicate their image, log parser, or symbolizer code. The Negroni 0367/0360 patches contain device-specific UFS layout and DWC3 handling; they are references only and must not be applied unchanged. The A52s UEFI status says USB device mode is unavailable, so native UDP 5140 logging is not considered viable until the gadget path is demonstrated. Persistent logging needs an A52s-specific storage plan.

The upstream CLIs and Rust/Cargo are installed on the current host. `a52s-dev` compiles and delegates to those tools; neither its success nor the shared XNU build proves A52s hardware support.

## Language and reuse rules

- Use existing crates.io libraries for standard formats and protocols, including `clap` for the CLI.
- Prefer existing OneiOS and iOSPlus10 crates/CLIs for image, phone, boot-log, panic-symbolization, and protocol work.
- New Rust code should be thin glue around those dependencies. Add C/C++ only for XNU, IOKit C++ interfaces, or vendor ABIs.
- Do not use Python in shipped/device code. Small development scripts may use it where necessary.
- Record source commit and license for every reused file. Linux kernel driver code is GPL-2.0 reference material unless a compatible license path is established.
