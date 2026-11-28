# Maintainer: dingdang66686
pkgname=waydroid
pkgver=1.6.3
pkgrel=6
pkgdesc="Rootless podman backend for Waydroid"
arch=('x86_64')
url="https://github.com/dingdang66686/waydroid-rootless"
license=('GPL-3.0-only')
depends=('python' 'python-gbinder>=1.3.0' 'python-gobject' 'python-dbus' 'gtk3' 'pulse-native-provider' 'podman' 'crun' 'passt')
optdepends=('waydroid-image: local Android images' 'python-pyclip: clipboard manager support')
provides=('waydroid-rootless')
conflicts=('waydroid-rootless')
replaces=('waydroid-rootless')
install="$pkgname.install"
_commit=9258a62c68d842810521a6bf244cceab2a1bb311
source=("$pkgname-$pkgver-${_commit:0:7}.tar.gz::https://github.com/dingdang66686/waydroid-rootless/archive/$_commit.tar.gz")
sha256sums=('9e8f575efa99b57d34d39db56a513da8ba7f3a74d5523a113e331fc29be28619')

package() {
  local src="$srcdir/waydroid-rootless-$_commit"

  ( cd "$src" && make install DESTDIR="$pkgdir" USE_SYSTEMD=0 USE_NFTABLES=0 )

  rm -f "$pkgdir/usr/bin/waydroid"
  install -Dm755 "$startdir/waydroid" "$pkgdir/usr/bin/waydroid"
  install -Dm644 "$startdir/waydroid.service" \
    "$pkgdir/usr/lib/systemd/user/waydroid.service"
  install -Dm644 "$startdir/waydroid@.service" \
    "$pkgdir/usr/lib/systemd/user/waydroid@.service"

  install -Dm644 "$src/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 "$src/README.md" "$pkgdir/usr/share/doc/$pkgname/README.md"
  if [ -f "$src/ROOTLESS.md" ]; then
    install -Dm644 "$src/ROOTLESS.md" "$pkgdir/usr/share/doc/$pkgname/ROOTLESS.md"
  fi
  if [ -f "$src/docs/known-issues.md" ]; then
    install -Dm644 "$src/docs/known-issues.md" "$pkgdir/usr/share/doc/$pkgname/known-issues.md"
  fi

  find "$pkgdir/usr/lib/waydroid" -name '__pycache__' -type d -prune -exec rm -rf {} +
}
