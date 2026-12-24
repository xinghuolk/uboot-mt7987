# MT7987 U-Boot for EZR37

This OpenWrt feed provides the `uboot-mt7987` package for EZR37. It
builds U-Boot and an MT7987 SPI NAND NMBM
FIP for development. It is disabled by default. The EZR37 device tree
overrides the reference board with 512 MiB RAM, GPIO1 active-low Reset
and a single Ethernet port. Web recovery and TFTP use the gigabit LAN
port (eth0, RTL8211FS over SGMII, MDIO 3, GPIO42 active-low reset).
The 2.5G WAN port is disabled in U-Boot only. Linux uses its own device tree.

The boot sequence and recovery paths still need validation on hardware.

## Sources

- [uboot-mt7987/src/](uboot-mt7987/src/) holds editable [MediaTek U-Boot](https://github.com/mtk-openwrt/u-boot)
  at `cecda4b7a198f8606c9f454ddf9a2a8fdf30a57c` plus the EZR37 defconfig and
  Web recovery changes. The SDK release is 2026.01.23.
- The package downloads [MediaTek TF-A](https://github.com/mtk-openwrt/arm-trusted-firmware)
  at `e06f258664198a901ff1c7c0c87802a115179451`. Its SHA-256 is
  `0c25762ed49f8add7e51769bbd91dea6f96c5bef69e5fa9da102f0a547d7d6f9`.
  The package builds BL31 and the host fiptool from this archive.
- The SPI NAND patch comes from
  the SDK feed under
  `autobuild/unified/global/bootloader_common/files/package/boot/uboot-mediatek`.

Edit U-Boot in `uboot-mt7987/src/`. OpenWrt copies it to the build directory before
applying the SDK patch. Keep generated objects out of the feed.

## Build

Select the EZR37 target in the MT7987 buildroot. Install an AArch64
cross compiler with GCC 10 or newer and host OpenSSL development headers.
The tested compiler is aarch64-linux-gnu-gcc 11.4. Override
`EZR37_CROSS_COMPILE` on the make command line for other prefixes.

Add the following line to the active `feeds.conf` if the feed is missing.
For a reproducible build replace `;main` with `^<full-commit-id>`.

```text
src-git mtkboot https://github.com/xinghuolk/uboot-mt7987.git;main
```

Run from the LEDE worktree.

```sh
./scripts/feeds update mtkboot
./scripts/feeds install -p mtkboot uboot-mt7987
make -j8 package/feeds/mtkboot/uboot-mt7987/compile CONFIG_PACKAGE_uboot-mt7987=y V=s
```

Outputs are in `bin/targets/mediatek/mt7987/uboot-mt7987/`. The raw
`u-boot.bin` is BL33. The `u-boot.fip` image contains BL31 and BL33,
with 8-byte alignment and a 2 MiB partition size limit. This build leaves
BL2, the root filesystem and the sysupgrade image unchanged.

Web recovery reads `ipaddr` and `netmask` together. Missing, invalid
or unconfigured values select `192.168.113.1/24` for that session only.
Reset, the boot menu and automatic recovery after a boot failure all
poll the LAN PHY every 100 ms until the link is ready or Ctrl+C is pressed.
The serial console reports the LAN link speed before printing the URL.

## Recovery checks on hardware

1. With Reset released, check that the MediaTek boot menu appears.
   From the console, run `button reset` with the button released and held.
2. Hold Reset during power-on. Release it when the serial console reports
   `Reset held`. The button is sampled twice, 30 ms apart, before the menu.
3. Connect only WAN. Verify that recovery keeps waiting for LAN and
   that no recovery page is reachable from WAN.
4. After at least 60 seconds, connect LAN. Check for `Recovery link up: LAN eth0`
   and open the page from a PC on the same subnet.
5. With both cables connected, run `httpd` and confirm only LAN can
   reach the page. Check that TFTP also uses LAN.
6. Test Ctrl+C during the wait and during HTTP service. Verify the original
   `ipaddr` and `netmask` with `printenv ipaddr netmask` in the console.
