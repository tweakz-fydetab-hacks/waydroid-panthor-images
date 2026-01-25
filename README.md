# waydroid-panthor-images

Pre-built Waydroid Android images with Panthor GPU support.

**Status: Experimental** - This package is in development and has not been fully tested yet.

## Overview

**Intended for FydeTab Duo** (Rockchip RK3588S). May work on other RK3588 devices with Panthor GPU but this is untested.

The images are sourced from [WillzenZou/armbian_fork_build](https://github.com/WillzenZou/armbian_fork_build) which provides Waydroid images built with Panthor GPU compatibility.

## Package Contents

- `system.img` - Android system image with Panthor GPU support
- `vendor.img` - Android vendor image

Images are installed to `/var/lib/waydroid/images/`.

## Build

```sh
makepkg -si
```

Note: The source tarball is ~800MB and the extracted images are ~5GB total.

## Related Packages

- `waydroid` - Required base Waydroid package
- `waydroid-panthor-config` - FydeTab Duo-specific binder and init services (recommended)

## License

Apache-2.0 (inherited from upstream Android images)
