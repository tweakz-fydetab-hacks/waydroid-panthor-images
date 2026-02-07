# Maintainer: itzTweak <itzTweak@pm.me>
pkgname=waydroid-panthor-images
pkgver=240416
pkgrel=1
pkgdesc="Pre-built Waydroid images with Panthor GPU support"
arch=('aarch64')
url="https://github.com/WillzenZou/armbian_fork_build"
license=('Apache')
depends=('waydroid')
optdepends=('waydroid-panthor-config: FydeTab Duo binder and init services')
install=${pkgname}.install
options=('!strip')

# GitHub release tarball containing system.img and vendor.img
source=("https://github.com/WillzenZou/armbian_fork_build/releases/download/willzen-armbian-24.5.0/2.waydroid-panthorv10-240416-v1.img.tar.gz")
sha256sums=('cdfa8dda6f91226dd5aafbdf687babb464c797c76bd96d14e89f7d258a711042')
noextract=("2.waydroid-panthorv10-240416-v1.img.tar.gz")

package() {
    # Create directories
    install -dm755 "${pkgdir}/var/lib/waydroid/images"

    # Extract and install Waydroid images
    cd "${srcdir}"
    tar xzf "2.waydroid-panthorv10-240416-v1.img.tar.gz"

    # Install images (these are large ~5GB total)
    install -Dm644 system.img "${pkgdir}/var/lib/waydroid/images/system.img"
    install -Dm644 vendor.img "${pkgdir}/var/lib/waydroid/images/vendor.img"
}
