# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=zte-f7615mv30-caldata
PKG_VERSION:=1.0.0
PKG_RELEASE:=1

PKG_MAINTAINER:=rodso
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/zte-f7615mv30-caldata
  SECTION:=utils
  CATEGORY:=Utilities
  DEPENDS:=@TARGET_zte_zx279133
  TITLE:=ZTE F7615MV30 factory MT7916 4 KiB WLAN EEPROM blob
endef

define Package/zte-f7615mv30-caldata/description
  Installs this F7615MV30 unit's factory 4 KiB MT7916 EEPROM calibration as
  /lib/firmware/mediatek/mt7916_eeprom.bin (plus the alternate names used by
  mt76/mt7915e) for the open-source mac80211/mt76 Wi-Fi driver. Needed because
  the ZWRT kernel@0x700000 layout reclaimed the OEM "wlan" calibration
  partition, so zte-wlan-caldata cannot extract it from MTD anymore.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/zte-f7615mv30-caldata/install
	$(INSTALL_DIR) $(1)/lib/firmware/mediatek
	$(INSTALL_DATA) ./files/MT7916_EEPROM.bin $(1)/lib/firmware/mediatek/mt7916_eeprom.bin
	$(INSTALL_DATA) ./files/MT7916_EEPROM.bin $(1)/lib/firmware/mediatek/mt7915_eeprom.bin
	$(INSTALL_DATA) ./files/MT7916_EEPROM.bin $(1)/lib/firmware/mediatek/mt7915_eeprom_dbdc.bin
	$(INSTALL_DATA) ./files/MT7916_EEPROM.bin $(1)/lib/firmware/mt7916_eeprom.bin
endef

$(eval $(call BuildPackage,zte-f7615mv30-caldata))