# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-libfeatures
pkgver=0.0.1
pkgrel=1
pkgdesc='ChromiumOS feature library (libfeatures)'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/featured'
license=('BSD-3-Clause')
depends=('cros-libchrome' 'cros-libbrillo' 'cros-system-api' 'dbus' 'glibc' 'openssl' 'protobuf')
makedepends=('clang' 'cros-common-mk' 'git' 'gn' 'lld' 'llvm' 'compiler-rt' 'ninja' 'pkgconf' 'python' 'python-jinja')
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  local base=""
  [[ -n "${CROS_LOCAL_SRC:-}" ]] || return 0
  base="$(cd "${startdir:-$PWD}" && cd "${CROS_LOCAL_SRC}" 2>/dev/null && pwd)" || return 0
  [[ -d "${base}/tree/src/platform2/featured" ]] && _local_src_dir="${base}/tree/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/src/platform2/featured" ]] && _local_src_dir="${base}/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/platform2/featured" ]] && _local_src_dir="${base}/platform2"
  return 0
}

_resolve_local_src
_patch_sha256='c985d500b1afbf226be89534df6dde3731f60e4ca78c7b142fca22dec2c54a63'
if [[ -n "${_local_src_dir}" ]]; then
  source=('0001-arch-portability.patch')
  sha256sums=("${_patch_sha256}")
else
  source=(
    'platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main'
    '0001-arch-portability.patch'
  )
  sha256sums=('SKIP' "${_patch_sha256}")
fi

prepare() {
  local src_dir="${srcdir}/platform2"
  _resolve_local_src
  [[ -z "${_local_src_dir}" ]] || src_dir="${_local_src_dir}"
  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"
  install -Dm644 "${src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  tar -C "${src_dir}/featured" --exclude='./.git' --exclude='__pycache__' --exclude='*.pyc' --exclude='*.pyo' -cf - . | tar -C "${srcdir}/work" -xf -
  install -Dm644 "${src_dir}/system_api/dbus/featured/default_states.json" "${srcdir}/work/default_states.json"
  cd "${srcdir}/work"
  patch -Np1 -i "${srcdir}/0001-arch-portability.patch"
}

build() {
  cd "${srcdir}/work"
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar
  export PKG_CONFIG_IGNORE_CONFLICTS=1
  rm -rf "${srcdir}/out"
  platform2-arch-build \
    --pkg featured \
    --src "${srcdir}/work" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --use-flags "" \
    --action deviterate \
    -- libfeatures libfeatures_pc
}

package() {
  install -Dm755 "${srcdir}/out/out/Default/lib/libfeatures.so" \
    "${pkgdir}/usr/lib/libfeatures.so"
  install -Dm644 "${srcdir}/out/out/Default/obj/featured/libfeatures.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libfeatures.pc"
  install -Dm644 "${srcdir}/work/feature_library.h" \
    "${pkgdir}/usr/include/featured/feature_library.h"
  install -Dm644 "${srcdir}/work/c_feature_library.h" \
    "${pkgdir}/usr/include/featured/c_feature_library.h"
  install -Dm644 "${srcdir}/work/feature_export.h" \
    "${pkgdir}/usr/include/featured/feature_export.h"
  install -Dm644 "${srcdir}/out/out/Default/gen/featured/early_boot_state_checks.h" \
    "${pkgdir}/usr/include/featured/early_boot_state_checks.h"
  install -Dm644 "${srcdir}/work/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
