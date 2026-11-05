# node-24-alpine

`docker.io/library/node:24-alpine` at `sha256:da569d43a16b0fb87cfd57abdbf55e8bf7175a19683ebca4328bbddb68061a4c` (linux/arm64), as `untainer build` made it:
tag `node-24-alpine-35fb96518a92`, layer `sha256:35fb96518a9226763addccd308972b9bd0db4c9d82a838bf07b057da38685189` (169230336 bytes uncompressed). Its boot bundle (`boot/`, 5 parts, 19193865 bytes) holds the chunks a start of the image reads, in the order it reads them. Used for
measurements on a real network and by untainer's site, not as a product: the official image,
unchanged.

## Alpine packages (Alpine 3.24.4, aarch64, unmodified)

| Packages | License | Build recipe |
| --- | --- | --- |
| `alpine-baselayout 3.7.2-r1`, `alpine-baselayout-data 3.7.2-r1` | GPL-2.0-only | [aports main/alpine-baselayout @ 60a7585bbab2](https://gitlab.alpinelinux.org/alpine/aports/-/tree/60a7585bbab2fa0f762504eb617dbca90216e31f/main/alpine-baselayout) |
| `alpine-keys 2.6-r0` | MIT | [aports main/alpine-keys @ b9f23becced4](https://gitlab.alpinelinux.org/alpine/aports/-/tree/b9f23becced4d7b3ccc0fa0f28530243ccd314a0/main/alpine-keys) |
| `alpine-release 3.24.4-r0` | MIT | [aports main/alpine-base @ 105b835acd99](https://gitlab.alpinelinux.org/alpine/aports/-/tree/105b835acd9971b9770fb61f5a1ddcc133c180dc/main/alpine-base) |
| `apk-tools 3.0.9-r0`, `libapk 3.0.9-r0` | GPL-2.0-only | [aports main/apk-tools @ 13685e8f2cf1](https://gitlab.alpinelinux.org/alpine/aports/-/tree/13685e8f2cf1c103cbba2fb9efcfcf19f4918df0/main/apk-tools) |
| `busybox 1.37.0-r31`, `busybox-binsh 1.37.0-r31`, `ssl_client 1.37.0-r31` | GPL-2.0-only | [aports main/busybox @ c3ef5d10e6ef](https://gitlab.alpinelinux.org/alpine/aports/-/tree/c3ef5d10e6ef6528852c51f0564963e2f8c1be19/main/busybox) |
| `ca-certificates-bundle 20261020-r0` | MPL-2.0 AND MIT | [aports main/ca-certificates @ e78f5987166c](https://gitlab.alpinelinux.org/alpine/aports/-/tree/e78f5987166c6ffbe23f6472e2e8f040298fe2da/main/ca-certificates) |
| `libatomic 15.2.0-r5`, `libgcc 15.2.0-r5`, `libstdc++ 15.2.0-r5` | GPL-2.0-or-later AND LGPL-2.1-or-later | [aports main/gcc @ 423a8ad043d0](https://gitlab.alpinelinux.org/alpine/aports/-/tree/423a8ad043d07f2c7546c8ec3e2b0384cda360ae/main/gcc) |
| `libcrypto3 3.5.9-r0`, `libssl3 3.5.9-r0` | Apache-2.0 | [aports main/openssl @ 29b9ec24b1b5](https://gitlab.alpinelinux.org/alpine/aports/-/tree/29b9ec24b1b5b39aeef51fa2a044210e2ec5258e/main/openssl) |
| `musl 1.2.6-r3`, `musl-utils 1.2.6-r3` | MIT; MIT AND BSD-2-Clause AND GPL-2.0-or-later | [aports main/musl @ 8f79d39391b4](https://gitlab.alpinelinux.org/alpine/aports/-/tree/8f79d39391b46d6dbf1800fb68b8212a21d5ee2e/main/musl) |
| `scanelf 1.3.9-r1` | GPL-2.0-only | [aports main/pax-utils @ c61801eeacb3](https://gitlab.alpinelinux.org/alpine/aports/-/tree/c61801eeacb3ffcd9c2025b09e402153bb93fb39/main/pax-utils) |
| `zlib 1.3.2-r1` | Zlib | [aports main/zlib @ 0afa2da0e8c8](https://gitlab.alpinelinux.org/alpine/aports/-/tree/0afa2da0e8c8051c6f8f64a7a388e5a259904245/main/zlib) |

## Not from Alpine

| What | License | Source |
| --- | --- | --- |
| Node.js 24.23.0 (`/usr/local/bin/node`, npm, corepack) | MIT, with the licenses of its bundled dependencies in its own LICENSE file | built by the image from https://nodejs.org/dist/v24.23.0/node-v24.23.0.tar.xz |
| Yarn 1.22.22 (`/opt/yarn-v1.22.22`) | BSD-2-Clause | https://github.com/yarnpkg/yarn/releases/tag/v1.22.22 |

The license texts of the Alpine packages are in `LICENSES.txt`.

## Corresponding source

The source is not in this repository: it is attached to the release [`node-24-alpine-35fb96518a92`](https://github.com/OskarLebuda/untainer-images/releases/tag/node-24-alpine-35fb96518a92) of
this image's tag. Its files, checked against the recipes' `sha512sums` where Alpine's:

| File | Size | Source of | What |
| --- | --- | --- | --- |
| [`protocols-6.4`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/protocols-6.4) | 3.1 kB | alpine-baselayout 3.7.2-r1, alpine-baselayout-data 3.7.2-r1 | upstream source |
| [`services-6.4`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/services-6.4) | 12.8 kB | alpine-baselayout 3.7.2-r1, alpine-baselayout-data 3.7.2-r1 | upstream source |
| [`aports-main-alpine-baselayout-60a7585bbab2.tar.gz`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/aports-main-alpine-baselayout-60a7585bbab2.tar.gz) | 10.7 kB | alpine-baselayout 3.7.2-r1, alpine-baselayout-data 3.7.2-r1 | Alpine's recipe and patches (aports main/alpine-baselayout at 60a7585bbab2) |
| [`apk-tools-v3.0.9.tar.gz`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/apk-tools-v3.0.9.tar.gz) | 392.4 kB | apk-tools 3.0.9-r0, libapk 3.0.9-r0 | upstream source |
| [`aports-main-apk-tools-13685e8f2cf1.tar.gz`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/aports-main-apk-tools-13685e8f2cf1.tar.gz) | 2.5 kB | apk-tools 3.0.9-r0, libapk 3.0.9-r0 | Alpine's recipe and patches (aports main/apk-tools at 13685e8f2cf1) |
| [`busybox-1.37.0.tar.bz2`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/busybox-1.37.0.tar.bz2) | 2.6 MB | busybox 1.37.0-r31, busybox-binsh 1.37.0-r31, ssl_client 1.37.0-r31 | upstream source |
| [`aports-main-busybox-c3ef5d10e6ef.tar.gz`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/aports-main-busybox-c3ef5d10e6ef.tar.gz) | 75.1 kB | busybox 1.37.0-r31, busybox-binsh 1.37.0-r31, ssl_client 1.37.0-r31 | Alpine's recipe and patches (aports main/busybox at c3ef5d10e6ef) |
| [`gcc-15.2.0.tar.xz`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/gcc-15.2.0.tar.xz) | 101.1 MB | libatomic 15.2.0-r5, libgcc 15.2.0-r5, libstdc++ 15.2.0-r5 | upstream source |
| [`aports-main-gcc-423a8ad043d0.tar.gz`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/aports-main-gcc-423a8ad043d0.tar.gz) | 44.2 kB | libatomic 15.2.0-r5, libgcc 15.2.0-r5, libstdc++ 15.2.0-r5 | Alpine's recipe and patches (aports main/gcc at 423a8ad043d0) |
| [`musl-1.2.6.tar.gz`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/musl-1.2.6.tar.gz) | 1.1 MB | musl 1.2.6-r3, musl-utils 1.2.6-r3 | upstream source |
| [`aports-main-musl-8f79d39391b4.tar.gz`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/aports-main-musl-8f79d39391b4.tar.gz) | 19.2 kB | musl 1.2.6-r3, musl-utils 1.2.6-r3 | Alpine's recipe and patches (aports main/musl at 8f79d39391b4) |
| [`pax-utils-1.3.9.tar.xz`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/pax-utils-1.3.9.tar.xz) | 123.6 kB | scanelf 1.3.9-r1 | upstream source |
| [`aports-main-pax-utils-c61801eeacb3.tar.gz`](https://github.com/OskarLebuda/untainer-images/releases/download/node-24-alpine-35fb96518a92/aports-main-pax-utils-c61801eeacb3.tar.gz) | 1.0 kB | scanelf 1.3.9-r1 | Alpine's recipe and patches (aports main/pax-utils at c61801eeacb3) |
