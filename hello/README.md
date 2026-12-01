# hello

Tag `hello-78fc67baa844`, layer `sha256:78fc67baa8446dd6fb9d37ac03d7eed962e72440fe9969ac9b35b5447ae913f6` (1949696 bytes uncompressed).

A static BusyBox serving a page on port 8080, a user `app` (uid 1000), and a small test program
three times (plain, with a file capability, setuid root). It is built by untainer's test suite
(`helloImage()` in `packages/untainer/test/support/images.ts`) from these Alpine v3.24 packages for
aarch64, used unmodified:

| Files in the image | Package | License | Build recipe |
| --- | --- | --- | --- |
| `/bin/busybox` and its applet links | `busybox-static` 1.37.0-r32 | GPL-2.0-only | [aports main/busybox @ b52cea3aa820](https://gitlab.alpinelinux.org/alpine/aports/-/tree/b52cea3aa8201f39769a614bd1a3d422eafc8a1c/main/busybox) |
| `/bin/busybox-extras` (httpd) | `busybox-extras` 1.37.0-r32 | GPL-2.0-only | [aports main/busybox @ b52cea3aa820](https://gitlab.alpinelinux.org/alpine/aports/-/tree/b52cea3aa8201f39769a614bd1a3d422eafc8a1c/main/busybox) |
| `/lib/ld-musl-aarch64.so.1` (the loader busybox-extras needs) | `musl` 1.2.6-r3 | MIT | [aports main/musl @ 8f79d39391b4](https://gitlab.alpinelinux.org/alpine/aports/-/tree/8f79d39391b46d6dbf1800fb68b8212a21d5ee2e/main/musl) |
| `/bin/probe`, `/bin/probe-bind` (with `cap_net_bind_service`), `/bin/probe-suid` (setuid root) | untainer's test program, statically linked with musl (Zig 0.16.0) | MIT (musl: MIT) | `probe.c` in the release below |

The license texts are in `LICENSES.txt`.

## Corresponding source

The source is not in this repository: it is attached to the release [`hello-78fc67baa844`](https://github.com/OskarLebuda/untainer-images/releases/tag/hello-78fc67baa844) of
this image's tag. Its files, checked against the recipes' `sha512sums` where Alpine's:

| File | Size | Source of | What |
| --- | --- | --- | --- |
| [`busybox-1.37.0.tar.bz2`](https://github.com/OskarLebuda/untainer-images/releases/download/hello-78fc67baa844/busybox-1.37.0.tar.bz2) | 2.6 MB | busybox-static 1.37.0-r32, busybox-extras 1.37.0-r32 | upstream source |
| [`aports-main-busybox-b52cea3aa820.tar.gz`](https://github.com/OskarLebuda/untainer-images/releases/download/hello-78fc67baa844/aports-main-busybox-b52cea3aa820.tar.gz) | 75.5 kB | busybox-static 1.37.0-r32, busybox-extras 1.37.0-r32 | Alpine's recipe and patches (aports main/busybox at b52cea3aa820) |
| [`probe.c`](https://github.com/OskarLebuda/untainer-images/releases/download/hello-78fc67baa844/probe.c) | 1.2 kB | `/bin/probe`, `/bin/probe-bind`, `/bin/probe-suid` | untainer's test program |
