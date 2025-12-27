# Maintainer: Your Name <your-email@example.com>
# Contributor: Aaron Coach <aur@awc.id.au>
# shellcheck shell=bash disable=SC2034,SC2154

pkgname=qwen-code
pkgver=0.6.0
_pkgver=0.6.0
pkgrel=1
pkgdesc="Qwen Code - AI-powered CLI coding agent (fork of gemini-cli)"
arch=(any)
url="https://github.com/QwenLM/qwen-code"
license=('Apache-2.0')
makedepends=('npm')
depends=('nodejs' 'bash')
optdepends=('git: for git integration'
            'python: for python-related features')
source=("https://registry.npmjs.org/@qwen-code/qwen-code/-/qwen-code-${pkgver}.tgz")
options=(!lto !strip !debug)
noextract=("$pkgname-${_pkgver}.tgz")
# Update this hash when updating the package
sha256sums=('SKIP')  # TODO: Replace with actual hash after verification

prepare() {
  # Verify the integrity of the downloaded package
  if [[ "$sha256sums" == "('SKIP')" ]]; then
    echo "WARNING: Checksum verification is disabled. Please update sha256sums in PKGBUILD."
    echo "To get the correct hash, run: sha256sum \"\${srcdir}/${pkgname}-${_pkgver}.tgz\""
  else
    echo "Verifying package integrity..."
    cd "${srcdir}"
    sha256sum -c <<< "${sha256sums[0]}  ${pkgname}-${_pkgver}.tgz"
    if [ $? -ne 0 ]; then
      echo "Checksum verification failed!"
      exit 1
    fi
  fi
}

package() {
  # Install the package globally to the package directory
  npm install -g --prefix "${pkgdir}/usr" "${srcdir}/${pkgname}-${_pkgver}.tgz"

  # Add completion and documentation if available
  # Create directories if they don't exist
  install -dm755 "${pkgdir}/usr/share/licenses/${pkgname}"
  install -Dm644 "${srcdir}/${pkgname}-${_pkgver}/package.json" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE" 2>/dev/null || true

  # Add shell completion if available
  install -dm755 "${pkgdir}/usr/share/bash-completion/completions" 2>/dev/null || true
  install -dm755 "${pkgdir}/usr/share/zsh/site-functions" 2>/dev/null || true
}

# vim:set ts=2 sw=2 et:
