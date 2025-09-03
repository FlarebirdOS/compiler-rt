pkgname=compiler-rt
pkgver=21.1.0
pkgrel=1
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
sha256sums=(b065a2686674d931f2696517965260b1c92ffd18a492efb847fafb54457d690f
    528347c84c3571d9d387b825ef8b07c7ad93e9437243c32173838439c3b6028f)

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
