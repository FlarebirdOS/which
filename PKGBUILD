pkgname=which
pkgver=2.23
pkgrel=1
pkgdesc="A utility to show the full path of commands"
arch=('x86_64')
url="https://savannah.gnu.org/projects/which"
license=('GPL-3.0-or-later')
groups=('base-devel')
depends=(
    'bash'
    'glibc'
)
source=(https://ftp.gnu.org/gnu/${pkgname}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(a2c558226fc4d9e4ce331bd2fd3c3f17f955115d2c00e447618a4ef9978a2a73)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
