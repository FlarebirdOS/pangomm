pkgname=(
    pangomm
    pangomm-docs
)
pkgbase=pangomm
pkgver=2.46.4
pkgrel=1
pkgdesc="C++ bindings for Pango"
arch=('x86_64')
url="https://www.gtkmm.org/"
license=('LGPL-2.1-or-later')
depends=(
    'cairomm'
    'glibmm'
    'libsigc++'
    'pango'
)
makedepends=(
    'cairomm-docs'
    'git'
    'glibmm-docs'
    'meson'
    'mm-common'
)
options=('!emptydirs')
source=(git+https://gitlab.gnome.org/GNOME/pangomm.git#commit=13629c78e2b3ed106bd3b3fbee3522e11bafd559)
sha256sums=(4873dee93552c8e360c91ee3f2878af95ea3786bf9b080dbcdd4e21134b6df5f)

pkgver() {
    cd ${pkgbase}

    git describe --tags | sed 's/[^-]*-g/r&/;s/-/+/g'
}

build() {
    cd ${pkgbase}

    local meson_args=(
        -D maintainer-mode=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_pangomm() {
    cd ${pkgbase}

    ${meson_install} ${pkgdir}

    # Split -docs
    _pick docs ${pkgdir}/usr/share/{devhelp,doc}
}

package_pangomm-docs() {
    pkgdesc+=" (documentation)"
    depends=()
    options=('!strip')

    mv docs/* ${pkgdir}
}
