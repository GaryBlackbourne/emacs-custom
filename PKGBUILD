# Maintainer: Juergen Hoetzel <juergen@archlinux.org>
# Maintainer: Frederik Schwan <freswa at archlinux dot org>
# Contributor: Jaroslav Lichtblau <svetlemodry@archlinux.org>
# Contributor: Renchi Raju <renchi@green.tam.uiuc.edu>

options=('!debug')

pkgbase=emacs
pkgdesc='The extensible, customizable, self-documenting real-time display editor'

pkgname=(emacs)
provides=(emacs)
conflicts=(emacs)

pkgver=31.1
pkgrel=1

arch=('x86_64')
url='https://www.gnu.org/software/emacs/emacs.html'
license=(GPL-3.0-or-later)

depends=(
  gmp
  gnutls
  lcms2
  libgccjit
  libotf
  libpng
  zlib
  libacl.so
  libdbus-1.so
  libfontconfig.so
  libfreetype.so
  libgdk-3.so
  libgdk_pixbuf-2.0.so
  libgif.so
  libgio-2.0.so
  libglib-2.0.so
  libgobject-2.0.so
  libgtk-3.so
  libharfbuzz.so
  libtree-sitter.so
)

makedepends=(
  gtk3
  libgccjit
  tree-sitter
)

source=(
  https://ftp.gnu.org/gnu/emacs/${pkgname}-${pkgver}.tar.xz{,.sig}
)

b2sums=(
    'c9f8cf37553c0e2913eb12d7e069735c23baca3b725332f17b4b4784d1e4987c9ae098dae669e65e49fa01d8b9a63e518b210640892216e0a9ae02e51f3d0581'
    'SKIP'
)

validpgpkeys=(
    '17E90D521672C04631B1183EE78DAE0F3115E06B'  # Eli Zaretskii <eliz@gnu.org>
    'CEA1DE21AB108493CC9C65742E82323B8F4353EE'  # Stefan Kangas <stefankangas@gmail.com>
    '8DC2487E51ABDD90B5C4753F0F56D0553B6D411B'  # Sean Whitton <spwhitton@spwhitton.name>
)

build() {
  local _confflags=(
    --sysconfdir=/etc
    --prefix=/usr
    --libexecdir=/usr/lib
    --localstatedir=/var
    --disable-build-details
    --without-compress-install
    --with-native-compilation
    --with-tree-sitter
    --with-mailutils
    --with-imagemagick
    --with-cairo
    --with-harfbuzz
    --with-libsystemd
    --with-modules
    --with-pgtk
  )

  export ac_cv_lib_gif_EGifPutExtensionLast=yes

  export CFLAGS='-O3 -freciprocal-math -frename-registers -funroll-loops -mtune=native -march=native -floop-parallelize-all -ftree-parallelize-loops'

  cd ${pkgname}-${pkgver}

  ./configure \
    "${_confflags[@]}"

  make
}

package_emacs() {

  cd ${pkgname}-${pkgver}
  make DESTDIR="${pkgdir}" install

  # fix user/root permissions on usr/share files
  chown -R root:root "${pkgdir}/usr/share/emacs/${pkgver}"
}
