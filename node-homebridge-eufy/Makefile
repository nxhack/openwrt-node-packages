# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NPM_SCOPE:=homebridge-plugins
PKG_NPM_NAME:=homebridge-eufy
PKG_NAME:=node-$(PKG_NPM_NAME)
PKG_VERSION:=5.0.0
PKG_RELEASE:=3

PKG_SOURCE:=$(PKG_NPM_NAME)-$(PKG_VERSION).tgz
PKG_SOURCE_URL:=https://registry.npmjs.org/@$(PKG_NPM_SCOPE)/$(PKG_NPM_NAME)/-/
PKG_HASH:=04345c9743ca1784a2128f1d6465cb4e13ae25c8922662b2f3e398edfb813974

PKG_MAINTAINER:=Hirokazu MORIKAWA <morikw2@gmail.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=node/host node-clean-modules/host
PKG_BUILD_PARALLEL:=0
PKG_BUILD_FLAGS:=no-mips16

include $(INCLUDE_DIR)/package.mk

define Package/node-homebridge-eufy
  SUBMENU:=Node.js
  SECTION:=lang
  CATEGORY:=Languages
  TITLE:=Control Eufy Security from homebridge
  URL:=https://www.npmjs.com/package/@homebridge-plugins/homebridge-eufy
  DEPENDS:=+node +node-homebridge +node-ffmpeg-for-homebridge
endef

define Package/node-homebridge-eufy/description
 Bring verified eufy device capabilities into Apple Home through Homebridge.
endef

TAR_OPTIONS+= --strip-components 1
TAR_CMD=$(HOST_TAR) -C $(1) $(TAR_OPTIONS)

NODEJS_CPU:=$(subst powerpc,ppc,$(subst aarch64,arm64,$(subst x86_64,x64,$(subst i386,ia32,$(ARCH)))))
TMPNPM:=$(shell mktemp -u XXXXXXXXXX)
NPM_CACHE_DIR:=$(if $(call qstrip,$(CONFIG_NODEJS_NPM_CACHE_DIR)),$(call qstrip,$(CONFIG_NODEJS_NPM_CACHE_DIR)),$(TMP_DIR))

TARGET_CFLAGS+=$(FPIC)
TARGET_CPPFLAGS+=$(FPIC)

define Build/Compile
	cd $(PKG_BUILD_DIR); \
	$(MAKE_VARS) \
	$(MAKE_FLAGS) \
	npm_config_nodedir=$(STAGING_DIR)/usr/ \
	$(if $(CONFIG_NODEJS_NPM_KEEP_CACHE), npm_config_cache=$(NPM_CACHE_DIR)/npm-cache-$(PKG_NPM_NAME),npm_config_cache=$(TMP_DIR)/npm-cache-$(TMPNPM)) \
	npm install --prefer-offline --no-audit --global-style --install-strategy=shallow --no-save --omit=dev --no-package-lock --ignore-scripts --omit=optional --no-optional --legacy-peer-deps
	rm -rf $(TMP_DIR)/npm-cache-$(TMPNPM)
	rm -f $(PKG_BUILD_DIR)/node_modules/.package-lock.json
	find $(PKG_BUILD_DIR)/node_modules -type d -empty -print0 | xargs -0 -r rmdir || true
	rm -rf $(PKG_BUILD_DIR)/node_modules/@homebridge/camera-utils/node_modules/ffmpeg-for-homebridge
	clean-modules -y -s -D $(PKG_BUILD_DIR)/node_modules "!**/*.@(jpg|jpeg)" "!**/*.svg" \
		"!**/*.png" "!**/*.gif" "!**/*.bmp" "!**/*.ico" "!**/*.webp" \
		"**/*.map" "**/*.map.js" "**/*.ts" "**/*.tsx" "**/*.cts" "**/*.mts"
	clean-modules -y -s -D $(PKG_BUILD_DIR)/dist "!**/*.@(jpg|jpeg)" "!**/*.svg" \
		"!**/*.png" "!**/*.gif" "!**/*.bmp" "!**/*.ico" "!**/*.webp" \
		"**/*.map" "**/*.map.js" "**/*.ts" "**/*.tsx" "**/*.cts" "**/*.mts"
endef

define Package/node-homebridge-eufy/install
	$(INSTALL_DIR) $(1)/usr/lib/node/@$(PKG_NPM_SCOPE)/$(PKG_NPM_NAME)
	$(CP) $(PKG_BUILD_DIR)/{package.json,LICENSE} \
		$(1)/usr/lib/node/@$(PKG_NPM_SCOPE)/$(PKG_NPM_NAME)/
	$(CP) $(PKG_BUILD_DIR)/{*.md,*.json} \
		$(1)/usr/lib/node/@$(PKG_NPM_SCOPE)/$(PKG_NPM_NAME)/
	$(CP) $(PKG_BUILD_DIR)/{dist,homebridge-ui,i18n,media,node_modules} \
		$(1)/usr/lib/node/@$(PKG_NPM_SCOPE)/$(PKG_NPM_NAME)/
	$(INSTALL_DIR) $(1)/usr/lib/node_modules/@$(PKG_NPM_SCOPE)
	$(LN) ../../node/@$(PKG_NPM_SCOPE)/$(PKG_NPM_NAME) \
		$(1)/usr/lib/node_modules/@$(PKG_NPM_SCOPE)/$(PKG_NPM_NAME)
endef

define Package/homebridge-eufy/preinst
#!/bin/sh
rm -rf /usr/lib/node_modules/homebridge-eufy || true
rm -rf /usr/lib/node/homebridge-eufy || true
endef

define Package/node-homebridge-eufy/postrm
#!/bin/sh
rm /usr/lib/node_modules/@homebridge-plugins/homebridge-eufy || true
rm -rf /usr/lib/node/@homebridge-plugins/homebridge-eufy || true
rmdir /usr/lib/node_modules/@homebridge-plugins || true
rmdir /usr/lib/node/@homebridge-plugins || true
endef

$(eval $(call BuildPackage,node-homebridge-eufy))
