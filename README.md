# untainer test images

Micro-images that untainer's tests run straight from this repository, by reference
(`gh:<owner>/<repo>/<path>#<tag>`). They are test fixtures, not products: small, built from pinned
packages, and replaced when the recipe changes. Pin a tag; `main` moves.

## hello

`hello/`, tag `hello-5ef55c661f82`, layer `sha256:5ef55c661f82b5fd0bec5881e566b881a64f3b0c87ae9f23e22e579364e86081` (2060288 bytes uncompressed).

A static BusyBox serving a page on port 8080, a user `app` (uid 1000), and a small test program
three times (plain, with a file capability, setuid root). It is built by untainer's test suite
(`helloImage()` in `packages/untainer/test/support/images.ts`) from these Alpine v3.24 packages for
aarch64, used unmodified:

| Files in the image | Package | License | Build recipe |
| --- | --- | --- | --- |
| `/bin/busybox` and its applet links | `busybox-static` 1.37.0-r32 | GPL-2.0-only | [aports main/busybox @ b52cea3aa820](https://gitlab.alpinelinux.org/alpine/aports/-/tree/b52cea3aa8201f39769a614bd1a3d422eafc8a1c/main/busybox) |
| `/bin/busybox-extras` (httpd) | `busybox-extras` 1.37.0-r32 | GPL-2.0-only | [aports main/busybox @ b52cea3aa820](https://gitlab.alpinelinux.org/alpine/aports/-/tree/b52cea3aa8201f39769a614bd1a3d422eafc8a1c/main/busybox) |
| `/lib/ld-musl-aarch64.so.1` (the loader busybox-extras needs) | `musl` 1.2.6-r3 | MIT | [aports main/musl @ 8f79d39391b4](https://gitlab.alpinelinux.org/alpine/aports/-/tree/8f79d39391b46d6dbf1800fb68b8212a21d5ee2e/main/musl) |
| `/bin/probe`, `/bin/probe-bind` (with `cap_net_bind_service`), `/bin/probe-suid` (setuid root) | untainer's test program, statically linked with musl (Zig 0.16.0) | MIT (musl: MIT) | `sources/probe.c` |

The license texts are in `LICENSES.txt`. The corresponding source of the GPL code in the image
is in `sources/`, checked against the recipes' `sha512sums`:

- busybox-static 1.37.0-r32, busybox-extras 1.37.0-r32: `sources/busybox-1.37.0.tar.bz2` (upstream) and `sources/aports-main-busybox-b52cea3aa820.tar.gz` (Alpine's recipe and patches)

`tools/publish-test-image.ts` in the untainer repository writes this repository's content.
