pkgname=libxkbfile
pkgver=1.1.3
pkgrel=1
pkgdesc="X11 keyboard file manipulation library"
arch=('x86_64')
url="https://gitlab.freedesktop.org/xorg/lib/libxkbfile"
license=('LicenseRef-libxkbfile')
depends=(
    'glibc'
    'libx11'
    'xorgproto'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/lib/libxkbfile-${pkgver}.tar.xz)
sha256sums=(a9b63eea997abb9ee6a8b4fbb515831c841f471af845a09de443b28003874bec)

build() {
    cd libxkbfile-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libxkbfile-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libxkbfile-${pkgver}

    make DESTDIR=${pkgdir} install
}

