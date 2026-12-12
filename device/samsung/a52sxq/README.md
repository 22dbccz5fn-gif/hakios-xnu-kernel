# Galaxy A52s 5G (`a52sxq`)

This target is a bring-up profile, not a bootable product profile. Read-only ADB has confirmed the exact SM-A528B 6 GB variant and generated a local A52s board package from its live tree. The board package is ignored and not committed; the raw tree remains outside the repository. The SoC family has an SM7325 profile at `device/qcom/sm7325.json`. Native UEFI/image transport and the iOS payload remain unresolved.

Known public hardware facts and port references are in [`Documentation/porting-a52sxq.md`](../../../Documentation/porting-a52sxq.md) and [`REFS.md`](../../../REFS.md).

Do not add guessed framebuffer, RAM, UFS, PMIC, GPIO, panel timing, or USB values. Do not copy firmware, a device-tree dump, or vendor binaries into this directory. The first board descriptor should be generated or checked against the exact A52s source tree using the repository's porting guide after the boot path is established.

Current known gaps:

- Mu-Silicium reports display and side buttons, but no internal UFS, USB device mode, SD card, or Windows/Linux boot. Read-only ADB independently confirms the 6 GB model's Linux-visible memory total.
- Samsung Download/Odin is not the standard `fastboot boot` flow assumed by the generic Qualcomm port guide.
- The tracker has community claims of boot, touch, and Bluetooth, but no public A52s source repository was listed when this project began. The live tree identifies an STM `stm,stm_ts` touch controller at I2C address `0x49`, which the existing HakiOS touch drivers do not support.
- No A52s GPU result is confirmed; Adreno 642L references are from other SM7325 devices.

## Build progress

On 2026-12-12, the arm64 XNU development kernel compiled and linked on macOS/Xcode 27.2 with the A52s board in its table. The loader also compiled but used a placeholder identity because the selected iOS DeviceTree is not present; its build output warns that Darwin will not start. No iOS system image or A52s boot image has been produced, and no handset boot has been attempted. The generated board files remain local and ignored. See [`Documentation/porting-a52sxq.md`](../../../Documentation/porting-a52sxq.md#host-build-record-2026-12-12) for the kernel artifact hash and details.
