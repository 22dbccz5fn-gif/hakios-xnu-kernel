# Galaxy A52s 5G (`a52sxq`)

This target is a bring-up placeholder, not a bootable product profile. The SoC family already has an SM7325 profile at `device/qcom/sm7325.json`; the board-specific product manifest and board data wait for a verified A52s device tree and a resolved UEFI/image transport.

Known public hardware facts and port references are in [`Documentation/porting-a52sxq.md`](../../../Documentation/porting-a52sxq.md) and [`REFS.md`](../../../REFS.md).

Do not add guessed framebuffer, RAM, UFS, PMIC, GPIO, panel timing, or USB values. Do not copy firmware, a device-tree dump, or vendor binaries into this directory. The first board descriptor should be generated or checked against the exact A52s source tree using the repository's porting guide after the boot path is established.

Current known gaps:

- Mu-Silicium reports display and side buttons, but no internal UFS, USB device mode, SD card, or Windows/Linux boot.
- Samsung Download/Odin is not the standard `fastboot boot` flow assumed by the generic Qualcomm port guide.
- The tracker has community claims of boot, touch, and Bluetooth, but no public A52s source repository was listed when this project began.
- No A52s GPU result is confirmed; Adreno 642L references are from other SM7325 devices.

## Build progress

On 2026-12-12, the shared arm64 XNU development kernel compiled and linked on macOS/Xcode 27.2. The board table contained QEMU and Redmi Note 10 JE only, so this is not an A52s kernel build yet. The loader also compiled but used a placeholder identity because the selected iOS DeviceTree is not present; its build output warns that Darwin will not start. No iOS system image or A52s boot image has been produced, and no handset boot has been attempted. See [`Documentation/porting-a52sxq.md`](../../../Documentation/porting-a52sxq.md#host-build-record-2026-12-12) for the kernel artifact hash and details.
