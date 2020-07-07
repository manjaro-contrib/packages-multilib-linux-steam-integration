# Maintainer: Stefano Capitani <stefanoatmanjarodotorg>
# Maintainer: Mark Wagie <mark@manjaro.org>

# Maintainer: Luca Weiss <luca (at) z3ntu (dot) xyz>

pkgname=linux-steam-integration
pkgver=0.7.3
pkgrel=3
pkgdesc="Helper for enabling better Steam integration on Linux"
url="https://github.com/clearlinux/linux-steam-integration"
arch=('x86_64')
license=('LGPL2.1')
depends=('gtk3' 'steam')
makedepends=('git' 'meson' 'gcc-multilib')
optdepends=('steam-native-runtime: A package for installing all required deps for the native runtime.')
source=("https://github.com/clearlinux/linux-steam-integration/releases/download/v$pkgver/linux-steam-integration-$pkgver.tar.xz"{,.asc})
sha512sums=('b68ae89c5e93d6424fe1b91666cac32c241f7f3cff24cf7f4f6b1ad57c1d537fbce60a6d64999c7e568f1f29152a44a7366d100c7ad1a70cdb1e0a8fb7cf8b6a'
            'SKIP')
validpgpkeys=('22512D02C191D39D5EC4FDCDBFF2F5A2CA201B84') # Ikey Doherty (Software Engineer, Intel Corporation) <ikey.doherty@intel.com>

prepare() {
	cd "$pkgname-$pkgver"
	# Allow steam to load private libpangocairo
	sed -i '/"libpango-1.0.so",/a \        \"libpangocairo-1.0.so",' src/intercept/main.c
}

build() {
  # 64-bit build
  arch-meson "$pkgname-$pkgver" build \
    -Dwith-shim=co-exist \
    -Dwith-frontend=true \
    -Dwith-steam-binary=/usr/bin/steam \
    -Dwith-new-libcxx-abi=true
  meson compile -C build

  # 32-bit build
  export CC="gcc -m32"
  export CXX="g++ -m32"
  export PKG_CONFIG_PATH="/usr/lib32/pkgconfig"

  arch-meson "$pkgname-$pkgver" build32 \
    -Dwith-shim=none \
    --libexecdir /usr/lib32 \
    --libdir /usr/lib32
  meson compile -C build32
}

package() {
  DESTDIR="$pkgdir" meson install -C build install
  DESTDIR="$pkgdir" meson install -C build32 install
}

