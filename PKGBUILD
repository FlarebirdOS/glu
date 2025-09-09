pkgname=glu
pkgver=9.0.3
pkgrel=1
pkgdesc="Mesa OpenGL utility library"
arch=('x86_64')
url="https://gitlab.freedesktop.org/mesa/glu"
license=('SGI-B-2.0' 'MIT')
depends=(
    'mesa'
    'gcc-libs'
    'glibc'
)
makedepends=('meson')
source=(https://archive.mesa3d.org/glu/${pkgname}-${pkgver}.tar.xz)
sha256sums=(bd43fe12f374b1192eb15fe20e45ff456b9bc26ab57f0eee919f96ca0f8a330f)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}

