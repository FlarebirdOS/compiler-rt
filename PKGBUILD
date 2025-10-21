pkgname=compiler-rt
pkgver=21.1.3
pkgrel=2
pkgdesc="Compiler runtime libraries for clang"
arch=('x86_64')
url="https://compiler-rt.llvm.org/"
license=('Apache-2.0 WITH LLVM-exception')
depends=('gcc-libs')
makedepends=(
    'llvm'
    'cmake'
    'ninja'
    'python'
)
makedepends_x86_64=('gcc-libs-32bit')
options=('!staticlibs')
source=(https://github.com/llvm/llvm-project/releases/download/llvmorg-${pkgver}/${pkgname}-${pkgver}.src.tar.xz
    https://github.com/llvm/llvm-project/releases/download/llvmorg-${pkgver}/cmake-${pkgver}.src.tar.xz)
sha256sums=(143b6ac5278788a9010f2464e77627945c1633706bb571b664e14a5350670d93
    4db6f028b6fe360f0aeae6e921b2bd2613400364985450a6d3e6749b74bf733a)

prepare() {

    mv cmake{-$pkgver.src,}
}

build() {
    cd ${pkgname}-${pkgver}.src

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D LLVM_LIBDIR_SUFFIX=64
        -D CMAKE_SKIP_RPATH=ON
        -D COMPILER_RT_INSTALL_PATH=/usr/lib64/clang/${pkgver%%.*}
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}.src

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
