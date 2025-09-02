# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Contributor: Caleb Maclennan <caleb@alerque.com>
# Contributor: Florian Bruhin (The Compiler) <archlinux.org@the-compiler.org>

pkgname=python-strictyaml
pkgver=1.7.3
pkgrel=4
pkgdesc="Type-safe YAML parser that parses a restricted subset of the YAML specificaton"
url="http://hitchdev.com/strictyaml"
arch=(any)
license=(MIT)
depends=(
  python
  python-dateutil
  python-ruamel.yaml.clib
)
makedepends=(
  git
  python-build
  python-installer
  python-setuptools
  python-wheel
)
source=("https://github.com/crdoconnor/strictyaml/archive/refs/tags/$pkgver.tar.gz")
b2sums=('SKIP')

build() {
  cd strictyaml-$pkgver
  python -m build --wheel --no-isolation
}

package() {
  cd strictyaml-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE.txt -t "$pkgdir/usr/share/licenses/$pkgname"
}

# vim:set sw=2 sts=-1 et:
