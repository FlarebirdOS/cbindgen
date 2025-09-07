pkgname=cbindgen
pkgver=0.29.0
pkgrel=1
pkgdesc="A tool for generating C bindings to Rust code"
arch=('x86_64')
url="https://github.com/mozilla/cbindgen"
license=('MPL-2.0')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=('rust')
source=(https://github.com/mozilla/cbindgen/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(6697f449d4a15d814d991249a611af961c97e36d9344c7ced6df35c5c25b40cc)

prepare() {
    cd ${pkgname}-${pkgver}

    cargo fetch --locked --target "$(rustc -vV | sed -n 's/host: //p')"
}

build() {
    cd ${pkgname}-${pkgver}

    export CARGO_PROFILE_RELEASE_DEBUG=2 CARGO_PROFILE_RELEASE_STRIP=false

    export CARGO_PROFILE_RELEASE_LTO=true CARGO_PROFILE_RELEASE_CODEGEN_UNITS=1

    cargo build --release --frozen
}

package() {
    cd ${pkgname}-${pkgver}

    install -Dm755 target/release/cbindgen -t ${pkgdir}/usr/bin/
}

