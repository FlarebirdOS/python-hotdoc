pkgname=python-hotdoc
pkgver=0.17.4
pkgrel=1
pkgdesc="The tastiest API documentation system"
arch=('x86_64')
url="https://github.com/hotdoc/hotdoc"
license=('LGPL-2.1-or-later')
depends=(
    'bash'
    'glib2'
    'glibc'
    'json-glib'
    'libxml2'
    'python'
    'python-appdirs'
    'python-dbus-deviation'
    'python-faust-cchardet'
    'python-feedgen'
    'python-lxml'
    'python-networkx'
    'python-pkgconfig'
    'python-pyyaml'
    'python-schema'
    'python-toposort'
    'python-wheezy-template'
)
makedepends=(
    'cmake'
    'git'
    'npm'
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(git+ssh://git@github.com/hotdoc/hotdoc#tag=${pkgver}
    git+ssh://git@github.com/MathieuDuponchelle/cmark
    git+ssh://git@github.com/PrismJS/prism
    git+ssh://git@github.com/hotdoc/hotdoc_bootstrap_theme
    0001-Simplify-deps-for-Python-3.11.patch)
sha256sums=(9ba11a71cb8e4c5fa2bb33bc4f27f5fee02cf8328b5f8a2bcb4986116f98d443
    SKIP
    SKIP
    SKIP
    865812a0c5a66822ece814e898b4b3ca46553ba51190adc944bb4f01c0db6cf0)

prepare() {
    cd ${pkgname#*-}

    patch -Np1 -i ${srcdir}/0001-Simplify-deps-for-Python-3.11.patch

    git submodule init
    git config submodule.cmark.url ${srcdir}/cmark
    git config submodule.hotdoc/extensions/syntax_highlighting/prism.url ${srcdir}/prism
    git config submodule.hotdoc/hotdoc_bootstrap_theme.url ${srcdir}/hotdoc_bootstrap_theme
    git -c protocol.file.allow=always submodule update

    # Fix build with CMake 4
    sed -e '/CMP0048/d' -i cmark/CMakeLists.txt

    # Fix build with GCC 15
    git cherry-pick -n adf8518431fafb78c9b47862a0a9a58824b6a421
}

build() {
    cd ${pkgname#*-}

    export CMAKE_POLICY_VERSION_MINIMUM=3.5

    export NODE_PATH=/usr/lib64/node_modules:/usr/lib64/node_modules/npm/node_modules

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
