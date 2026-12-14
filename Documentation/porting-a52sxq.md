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

The phone has a `/dev/block/by-name/win` partition of about 41 GiB. The iOS boot flow must start this port's loader and XNU payload directly; it must never enumerate UEFI boot entries to select or chainload Windows, nor use Windows as a fallback. Keep that partition outside any Darwin image placement or write path. The current loader source has no EFI `LoadImage`/`StartImage` chainloader; its UFS service exposes storage to Darwin and its DSU writer is bounded to the named Android `system_gsi` extents. A52s-specific UEFI and framebuffer support are not configured, so no image is ready to boot. Only the partition label and size metadata have been queried; the partition contents remain untouched.

## Work sequence

1. **Boot-chain feasibility:** inspect `arminask/old-edk2-a52sxq`, the Mu-Silicium status, HackiOS UEFI loader assumptions, and Samsung Download/Odin flow. Resolve how to load a RAM image given missing UEFI internal storage and USB device mode. Record the exact model and region from the owner only if needed; never ask for serial/IMEI.
2. **Board data:** obtain a source device-tree description through public source or a user-controlled, redacted extraction. Derive memory map, CPU/interrupt layout, clocks, PMIC, UFS, display and USB facts. Until values are evidenced, keep the board unconfigured and unbootable rather than guessing.
3. **Screen and first XNU console:** reuse the UEFI framebuffer if confirmed; then bring up loader and kernel diagnostics before enabling other hardware. Keep software-rendered UI as the initial proof point.
4. **Storage, touch and buttons:** begin with UEFI input/display findings, then map UFS and FTS556A wiring from the A52s device/kernel sources. Do not port GPL code wholesale; use Linux sources to understand register behavior and implement compatible project code.
5. **GPU:** inspect the same-GPU HackiOS code and Adreno 642L tracker reports first, then Freedreno/MSM hardware references. Add fault logging/recovery. Test UI surfaces and unsupported Metal functions before making acceleration status claims; monitor for black UI, faults and memory pressure.
6. **Wi-Fi and audio:** map WCN6750 firmware/interface and WCD9380/TAS256x routing, then follow the closest SM7325 port. Cellular modem support follows only after basic networking and audio paths are stable.
7. **Tracker updates:** after a public fork exists, add repo/device lineage and mark only actual implementation work in progress. After a boot, update areas automatically as chosen in `~/.config/iosonand/agent-prefs.json`, each backed by a pushed log/doc. Release/progress posts are off. Images/video always require separate approval.

Risks: native boot may require Odin flashing and bootloader unlock; unlocking may erase user data and can affect Samsung security-dependent features. UEFI currently lacks internal storage and USB device mode, so image transport and durable boot logs are open risks. Native GPU acceleration is complex and can hang the device; use the loader's recoverable path and never enable speculative register programming on the first boot.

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
