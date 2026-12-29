# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=hqos
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

PKG_FLAGS:=nonshared

include $(INCLUDE_DIR)/package.mk

define Package/hqos
  SECTION:=net
  CATEGORY:=Network
  TITLE:=MediaTek MT7621 hardware QoS
  DEPENDS:=@TARGET_ramips_mt7621 +tc-tiny +kmod-sched-core +nftables
endef

define Package/hqos/description
Shapes the upload of an Ethernet interface with the hardware scheduler of
MT7621, which also works with hardware flow offloading. Traffic is assigned to
classes by local and remote IP address, protocol and port.
endef

define Build/Compile
endef

define Package/hqos/conffiles
/etc/config/hqos
endef

define Package/hqos/install
	$(INSTALL_DIR) $(1)/etc/config $(1)/etc/init.d $(1)/etc/hotplug.d/iface \
		$(1)/usr/share/nftables.d/ruleset-post
	$(INSTALL_CONF) ./files/hqos.config $(1)/etc/config/hqos
	$(INSTALL_BIN) ./files/hqos.init $(1)/etc/init.d/hqos
	$(INSTALL_DATA) ./files/hqos.hotplug $(1)/etc/hotplug.d/iface/15-hqos
	$(LN) /var/run/hqos.nft $(1)/usr/share/nftables.d/ruleset-post/hqos.nft
endef

$(eval $(call BuildPackage,hqos))
