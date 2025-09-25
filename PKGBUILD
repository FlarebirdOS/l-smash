pkgname=l-smash
pkgver=2.14.5
pkgrel=1
pkgdesc="MP4 muxer and other tools"
arch=('x86_64')
url="https://github.com/l-smash/l-smash"
license=('ISC')
depends=('glibc')
source=(https://github.com/l-smash/l-smash/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(e6f7c31de684f4b89ee27e5cd6262bf96f2a5b117ba938d2d606cf6220f05935)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --prefix=/usr
        --libdir=/usr/lib64
        --enable-shared
        --disable-static
        --extra-cflags="${CFLAGS}"
        --extra-ldflags="${LDFLAGS}"
        --cc="${CHOST}-gcc"
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
