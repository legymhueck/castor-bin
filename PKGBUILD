# Maintainer: MicLeh <micleh at proton dot me>
pkgname=castor-bin
pkgver=1.4.3
pkgrel=1
pkgdesc="CLI that extracts video streams from websites and casts them to DLNA/UPnP and Chromecast devices"
arch=('x86_64')
url="https://github.com/stupside/castor"
license=('MIT')
depends=(
  'ffmpeg'
  'chromium'
)
provides=('castor')
conflicts=('castor')

source_x86_64=(
  "castor_${pkgver}_linux_amd64.tar.gz::https://github.com/stupside/castor/releases/download/v${pkgver}/castor_${pkgver}_linux_amd64.tar.gz"
)

sha256sums_x86_64=('5d4988245252caf31fae1dc6fbe5601811fbec5d5d1b060e7abca15dbde9db01')

package() {
  install -Dm755 castor "${pkgdir}/usr/bin/castor"

  [[ -f LICENSE ]] && \
    install -Dm644 LICENSE \
      "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"

  [[ -f README.md ]] && \
    install -Dm644 README.md \
      "${pkgdir}/usr/share/doc/${pkgname}/README.md"
}
