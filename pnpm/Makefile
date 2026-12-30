# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=pnpm
PKG_VERSION:=12.31.0
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_SUBDIR:=$(PKG_NAME)-$(PKG_VERSION)
PKG_SOURCE_URL_FILE:=v$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/pnpm/pnpm/archive/refs/tags/
PKG_HASH:=5b0163792888cbbb9540fce420214e2de4c2f0f7d0293718fa3ca2a356dd8de8

PKG_MAINTAINER:=Hirokazu MORIKAWA <morikw2@gmail.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_PARALLEL:=1
HOST_BUILD_PARALLEL:=1

# The Rust code is a static library inside ...
RUST_PREFER_DYNAMIC:=0

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/host-build.mk
include $(INCLUDE_DIR)/rust-package.mk

PKG_BUILD_DEPENDS+=$(RUST_PKG_BUILD_DEPENDS)
PKG_CONFIG_DEPENDS+=$(RUST_PKG_CONFIG_DEPENDS)

define Package/pnpm
  SUBMENU:=Node.js
  SECTION:=lang
  CATEGORY:=Languages
  TITLE:=Fast, disk space efficient package manager (v12)
  URL:=https://github.com/pnpm/pnpm
  DEPENDS:=@(!i386) $(RUST_ARCH_DEPENDS)
  CONFLICTS:=node-pnpm
  PROVIDES:=node-pnpm
endef

define Package/pnpm/description
 Fast, disk space efficient package manager. The pnpm CLI is implemented in Rust.
endef

define Build/Compile
	cd $(PKG_BUILD_DIR)/pnpm && \
	$(CARGO_PKG_VARS) \
	cargo build --release --locked $(filter -j%,$(MAKE_J)) --target $(RUSTC_TARGET_ARCH) -p pnpm-cli
endef

define Package/pnpm/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/target/$(RUSTC_TARGET_ARCH)/release/pnpm $(1)/usr/bin/
endef

define Host/Compile
	cd $(HOST_BUILD_DIR)/pnpm && \
	RUSTC="$(STAGING_DIR_HOST)/bin/rustc" \
	CARGO_HOME="$(STAGING_DIR_HOSTPKG)/cargo" \
	CARGO_PROFILE_RELEASE_LTO=false \
	$(STAGING_DIR_HOST)/bin/cargo build --release --locked $(filter -j%,$(HOST_JOBS)) -p pnpm-cli
endef

define Host/Install
	$(INSTALL_DIR) $(STAGING_DIR_HOSTPKG)/bin
	$(INSTALL_BIN) $(HOST_BUILD_DIR)/target/release/pnpm $(STAGING_DIR_HOSTPKG)/bin/
endef

$(eval $(call HostBuild))
$(eval $(call BuildPackage,pnpm))
