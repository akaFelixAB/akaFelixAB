## Linux kernel contributions

Three driver fixes accepted by Linux kernel maintainers: two applied as
standalone commits and one folded into a driver-introduction commit.

### I2C — Annotate the Diolan U2C serial number as little-endian

Changed the adapter's serial number from `u32` to `__le32`, since the value
is already little-endian. This makes the type match the existing
`le32_to_cpu()` conversion and resolves a Sparse endianness warning. No
functional change.

Applied to `i2c/i2c` by Andi Shyti on November 30, 2026.

[Patch v3](https://lore.kernel.org/all/20261128-i2c-diolan-u2c-unaligned-v3-1-a1343865404b@gmail.com/) ·
[Maintainer confirmation](https://lore.kernel.org/all/aw1XXh58H0Pq1ZPD@zenone.zhora.eu/) ·
[Commit `177501be260d`](https://git.kernel.org/pub/scm/linux/kernel/git/andi.shyti/linux.git/commit/?id=177501be260dae21d8b095a4ec4c98714a4d9c68)

### USB — Fix a null-pointer assignment in the Freescale USB PHY driver

Changed `fsl_otg_set_peripheral()` to assign `NULL` rather than integer `0`
to `otg->gadget`, resolving a Sparse warning without changing runtime behavior.

Applied to `usb-next` by Greg Kroah-Hartman.

[Patch](https://patch.msgid.link/20261127-fsl-usb-null-pointer-v1-1-1d10607f9f39@gmail.com) ·
[Commit `37e1641b00d7`](https://git.kernel.org/pub/scm/linux/kernel/git/gregkh/usb.git/commit/?id=37e1641b00d72da781f79d3d5cd4a17b11db37fc)

### Raspberry Pi — Make an unused result pointer explicit in the VideoCore driver

Passed `NULL` for the unused result buffer in
`vc_sm_vchi_client_vc_mem_req_reply()`, resolving a Sparse warning in the
VideoCore shared-memory driver.

Folded into `platform/raspberrypi: Add VideoCore shared memory support`
by Florian Fainelli on December 4, 2026.

[Patch](https://lore.kernel.org/all/20261204-raspberrypi-vc-sm-null-result-v1-1-a25cc4451bcd@gmail.com/) ·
[Maintainer reply](https://lore.kernel.org/all/18496d70-6722-46b0-8db6-37b8d561ae1f@gmail.com/)
