# Galaxy A52s 5G (`a52sxq`)

This target is a bring-up placeholder, not a bootable product profile. The SoC family already has an SM7325 profile at `device/qcom/sm7325.json`; the board-specific product manifest and board data wait for a verified A52s device tree and a resolved UEFI/image transport.

Known public hardware facts and port references are in [`Documentation/porting-a52sxq.md`](../../../Documentation/porting-a52sxq.md) and [`REFS.md`](../../../REFS.md).

Do not add guessed framebuffer, RAM, UFS, PMIC, GPIO, panel timing, or USB values. Do not copy firmware, a device-tree dump, or vendor binaries into this directory. The first board descriptor should be generated or checked against the exact A52s source tree using the repository's porting guide after the boot path is established.

Current known gaps:

- Mu-Silicium reports display and side buttons, but no internal UFS, USB device mode, SD card, or Windows/Linux boot.
- Samsung Download/Odin is not the standard `fastboot boot` flow assumed by the generic Qualcomm port guide.
- The tracker has community claims of boot, touch, and Bluetooth, but no public A52s source repository was listed when this project began.
- No A52s GPU result is confirmed; Adreno 642L references are from other SM7325 devices.
