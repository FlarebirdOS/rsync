pkgname=rsync
pkgver=3.4.1
pkgrel=1
pkgdesc="A fast and versatile file copying tool for remote and local files"
arch=('x86_64')
url="https://rsync.samba.org"
license=('GPL-3.0-or-later')
depends=(
    'acl'
    'lz4'
    'openssl'
    'popt'
    'xxhash'
    'zlib'
    'zstd'
)
makedepends=('python-commonmark')
source=(https://www.samba.org/ftp/rsync/src/${pkgname}-${pkgver}.tar.gz
    rsyncd.conf)
sha256sums=(2924bcb3a1ed8b551fc101f740b9f0fe0a202b115027647cf69850d65fd88c52
    733ccb571721433c3a6262c58b658253ca6553bec79c2bdd0011810bb4f2156b)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-xxhash
        --enable-openssl
        --enable-zstd
        --enable-lz4
        --enable-ipv6
        --enable-acl-support
        --without-included-popt
        --without-included-zlib
        --disable-debug
        --with-rrsync
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    # install support scripts to doc
    for i in support/*; do
        install -Dm0644 ${i} ${pkgdir}/usr/share/doc/rsync/${i}
    done
    install -Dm0644 tech_report.tex ${pkgdir}/usr/share/doc/rsync/tech_report.tex

    install -Dm0644 ${srcdir}/rsyncd.conf ${pkgdir}/etc/rsyncd.conf

    install -Dm0644 packaging/systemd/rsync.service ${pkgdir}/usr/lib/systemd/system/rsyncd.service
    install -Dm0644 packaging/systemd/rsync.socket ${pkgdir}/usr/lib/systemd/system/rsyncd.socket
    install -Dm0644 packaging/systemd/rsync@.service ${pkgdir}/usr/lib/systemd/system/rsyncd@.service
}
