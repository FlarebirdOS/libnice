pkgname=libnice
pkgver=0.1.22
pkgrel=1
pkgdesc="Nice: GLib ICE library"
arch=('x86_64')
url="https://libnice.freedesktop.org/"
license=('MPL-1.1 OR LGPL-2.1-only')
depends=(
    'glib2'
    'glibc'
    'gnutls'
    'gupnp-igd'
)
makedepends=(
    'git'
    'glib2-devel'
    'gobject-introspection'
    'graphviz'
    'gstreamer'
    'gtk-doc'
    'meson'
)
source=(git+https://gitlab.freedesktop.org/libnice/libnice.git#tag=${pkgver}
    0001-Update-for-gupnp-igd-1.6.patch)
sha256sums=(102a4089ab858974bcf8979ae255921b92f0a2b751652ee26fa831fba4064751
    e7b423c3eebd4ff66f5b28ff46e7d0021614e888e077dedaba4dbbdea7f922fb)

prepare() {
    cd ${pkgname}

    # https://gitlab.freedesktop.org/libnice/libnice/-/merge_requests/255
    git apply -3 ${srcdir}/0001-Update-for-gupnp-igd-1.6.patch

    # https://gitlab.freedesktop.org/libnice/libnice/-/issues/181
    git cherry-pick -n e4d838024b4b96fe4787afaa5d2d99dc9653104b
}

build() {
    cd ${pkgname}

    local meson_args=(
        -D gtk_doc=enabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}
}
