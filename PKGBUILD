# Maintainer: MicLeh <micleh at proton dot me>
pkgname=castor-bin
pkgver=2.6.1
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
  "castor_v${pkgver}_linux_amd64.tar.gz::https://github.com/stupside/castor/releases/download/v${pkgver}/castor_v${pkgver}_linux_amd64.tar.gz"
)

sha256sums_x86_64=('4c412325aa852ed47470f7a6316e06a255118249ebc4f5f7f70c76c31f887dd4')

package() {
  install -Dm755 castor "${pkgdir}/usr/bin/castor"

  [[ -f LICENSE ]] && \
    install -Dm644 LICENSE \
      "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"

  [[ -f README.md ]] && \
    install -Dm644 README.md \
      "${pkgdir}/usr/share/doc/${pkgname}/README.md"
}
