# SPDX-License-Identifier: GPL-2.0

include $(TOPDIR)/rules.mk

PKG_NAME:=uboot-mt7987
PKG_VERSION:=2026.01.23
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0 GPL-2.0+ BSD-3-Clause
PKG_LICENSE_FILES:=Licenses/README tf-a/license.rst
PKG_TARGETS:=bin
PKG_FLAGS:=nonshared
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/uboot-mt7987
  SECTION:=boot
  CATEGORY:=Boot Loaders
  TITLE:=EZR37 MT7987B SPI NAND NMBM U-Boot and FIP
  URL:=https://github.com/xinghuolk/uboot-mt7987
  DEPENDS:=@TARGET_mediatek_mt7987_DEVICE_mt7987b-ezr37 @!IN_SDK
  DEFAULT:=n
endef

export GCC_HONOUR_COPTS=s

TFA_REV:=e06f258664198a901ff1c7c0c87802a115179451
TFA_SOURCE:=arm-trusted-firmware-$(TFA_REV).tar.gz

define Download/mt7987-tfa
  FILE:=$(TFA_SOURCE)
  URL:=https://codeload.github.com/mtk-openwrt/arm-trusted-firmware/tar.gz
  URL_FILE:=$(TFA_REV)
  HASH:=0c25762ed49f8add7e51769bbd91dea6f96c5bef69e5fa9da102f0a547d7d6f9
endef
$(eval $(call Download,mt7987-tfa))

TFA_DIR:=$(PKG_BUILD_DIR)/tf-a
TFA_OUT:=$(TFA_DIR)/build/mt7987/release
FIPTOOL:=$(TFA_OUT)/tools/fiptool/fiptool
# U-Boot 2026.01 requires GCC >= 10. This LEDE tree uses GCC 7.5.
EZR37_CROSS_COMPILE?=aarch64-linux-gnu-
UBOOT_FLAGS:=CROSS_COMPILE=$(EZR37_CROSS_COMPILE) HOSTCC="$(HOSTCC)" \
	HOSTCFLAGS="$(HOST_CFLAGS) $(HOST_CPPFLAGS) -std=gnu11" \
	HOSTLDFLAGS="$(HOST_LDFLAGS)" LOCALVERSION="-EZR37"

define Build/Prepare
	$(call Build/Prepare/Default)
	$(INSTALL_DIR) $(TFA_DIR)
	tar -xzf $(DL_DIR)/$(TFA_SOURCE) --strip-components=1 -C $(TFA_DIR)
endef

define Build/Configure
	+$(MAKE) -C $(PKG_BUILD_DIR) $(UBOOT_FLAGS) mt7987b_ezr37_defconfig
	$(PKG_BUILD_DIR)/scripts/config --file $(PKG_BUILD_DIR)/.config --disable TOOLS_LIBCRYPTO
endef

define Build/Compile
	+$(MAKE) $(PKG_JOBS) -C $(PKG_BUILD_DIR) $(UBOOT_FLAGS) all
	+$(MAKE) $(PKG_JOBS) -C $(TFA_DIR) CROSS_COMPILE=$(EZR37_CROSS_COMPILE) \
		PLAT=mt7987 BOOT_DEVICE=spim-nand SPIM_CTRL=0 BOARD_BGA=1 \
		HAVE_DRAM_OBJ_FILE=yes DRAM_USE_COMB=1 bl31 fiptool
	$(FIPTOOL) create --soc-fw $(TFA_OUT)/bl31.bin \
		--nt-fw $(PKG_BUILD_DIR)/u-boot.bin --align 8 $(PKG_BUILD_DIR)/u-boot.fip
	$(FIPTOOL) info $(PKG_BUILD_DIR)/u-boot.fip
	test "$$$$(stat -c %s $(PKG_BUILD_DIR)/u-boot.fip)" -le 2097152
endef

define Package/uboot-mt7987/install
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/u-boot.bin $(1)/u-boot.bin
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/u-boot.fip $(1)/u-boot.fip
endef

$(eval $(call BuildPackage,uboot-mt7987))
