# U-Boot Build Configuration – Raspberry Pi 4

Based on the [U-Boot documentation for the Raspberry Pi 4](https://docs.u-boot.org/en/latest/board/broadcom/raspberrypi.html), we use `rpi_arm64_defconfig` as the default configuration for our target board.

## 1. Fetching the U-Boot source

```bash
git clone --depth=1 --branch v2026.07 https://github.com/u-boot/u-boot.git
```

We clone the U-Boot repository using `--depth=1`, which creates a **shallow clone** containing only the latest commit reachable from the specified branch or tag.

This limits the Git history fetched to a single commit, reducing network bandwidth consumption and local disk usage. This is sufficient for our assignment, as we do not need the full repository history.

## 2. Device Tree and Raspberry Pi 4 Boot Firmware

The source of the Device Tree Blob (DTB) depends on the boot environment:

- **QEMU:** U-Boot can use its built-in Device Tree or the Device Tree provided by QEMU, depending on the configuration. In our setup, U-Boot provides the DTB passed to the Linux kernel.
- **Physical Raspberry Pi 4:** The Raspberry Pi boot firmware supplies the DTB, which U-Boot can use and pass on to the Linux kernel.

### Raspberry Pi 4 firmware artifacts

The Raspberry Pi 4 relies on proprietary Broadcom boot firmware to initialise the hardware and prepare the system for booting.

The firmware files are available under `firmware/boot/`. Not all files in this directory are required for every boot configuration.

For this assignment, the following firmware components are selected:

| File | Purpose |
|---|---|
| `bootcode.bin` | Secondary bootloader used in applicable Raspberry Pi boot configurations. |
| `start4.elf` | Raspberry Pi 4 firmware responsible for hardware initialisation and loading subsequent boot components. |
| `fixup4.dat` | Companion firmware data file used by `start4.elf`. |

The Raspberry Pi 4 Device Tree Blob is:

- `bcm2711-rpi-4-b.dtb`

Additionally, we use the following Device Tree Overlay:

- `overlays/disable-bt.dtbo`

This overlay disables Bluetooth and allows the primary UART to be used through the GPIO header for serial console access, subject to the UART configuration.

### Booting on SD card in Raspberry Pi

**For booting U-Boot on physical Raspberry Pi 4 hardware, the selected firmware artifacts have been stored in separately created directory `boot`**, DTB and overlay are copied into a dedicated boot partition directory, along with a `config.txt` configuration file.

The Raspberry Pi firmware reads `config.txt` to determine which boot components and configuration options to use.

### Testing with QEMU

For this assignment, we are testing U-Boot under QEMU rather than on physical Raspberry Pi 4 hardware.

Therefore, we do not need the Raspberry Pi proprietary firmware artifacts (`bootcode.bin`, `start4.elf` and `fixup4.dat`) for this test.

We can launch the compiled U-Boot binary directly from the U-Boot build directory using QEMU.

## 3. Cross-compilation environment

Before configuring and building U-Boot, we set the following environment variables:

```bash
export PATH=/media/meena/2TB/iomicocourse/yocto-introduction-course/aarch64--glibc--stable-2026.08-1/bin:$PATH

export CROSS_COMPILE=aarch64-linux-
export ARCH=arm64
```

- `PATH`: Adds the AArch64 cross-compilation toolchain binaries to the executable search path.
- `CROSS_COMPILE`: Specifies the cross-toolchain prefix used by the build system to locate tools such as `aarch64-linux-gcc` and `aarch64-linux-ld`.
- `ARCH`: Specifies the target architecture for the Linux kernel-style build system. Here, `arm64` identifies the 64-bit ARM architecture.