include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=tcp-brutal
PKG_VERSION:=2.0.2
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/HyNetworks/tcp-brutal/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=f9742160f60904de5a984a0246f729f160ba1da8a1bc528bdf2ff1d41f34d639

PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=HyNetworks

include $(INCLUDE_DIR)/package.mk

define KernelPackage/tcp-brutal
  SUBMENU:=Network Support
  TITLE:=TCP Brutal congestion control (v2)
  FILES:=$(PKG_BUILD_DIR)/brutal.ko
  AUTOLOAD:=$(call AutoProbe,brutal)
endef

define KernelPackage/tcp-brutal/description
  TCP Brutal is Hysteria's congestion control algorithm ported to TCP,
  packaged as a Linux kernel module (v2 with destination rule support).
endef

define Package/brutalctl
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Control utility for TCP Brutal v2 destination rules
  URL:=https://github.com/HyNetworks/tcp-brutal
  DEPENDS:=+kmod-tcp-brutal +ip-full
endef

define Package/brutalctl/description
  CLI tool to manage TCP Brutal v2 destination rules via
  /proc/net/tcp_brutal/rules and iproute2 congctl routes.
endef

define Build/Compile
	+$(KERNEL_MAKE) M=$(PKG_BUILD_DIR) modules
	$(MAKE) -C $(PKG_BUILD_DIR)/tools \
		CC="$(TARGET_CC)" \
		CFLAGS="$(TARGET_CFLAGS) -std=c99 -Wall -Wextra" \
		brutalctl
endef

define Package/brutalctl/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/tools/brutalctl $(1)/usr/bin/brutalctl
endef

$(eval $(call KernelPackage,tcp-brutal))
$(eval $(call BuildPackage,brutalctl))
