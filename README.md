# untainer test images

Micro-images that untainer's tests and site run straight from this repository, by reference
(`gh:<owner>/<repo>/<path>#<tag>`, `jsdelivr:<owner>/<repo>/<path>#<tag>`). They are test
fixtures, not products, and are replaced when the recipe changes. Pin a tag; `main` moves.

**Published tags are immutable.** A tag (`<image>-<first 12 of its layer digest>`) is never moved
and never deleted, with its release, so that every reference pinned to it keeps working. A new
version of an image is a new tag. The one exception: on 2026-12-06 the three tags were moved
once, to commits rewritten for their author address, with the same files.

Each image's README lists its packages and their licenses, its license texts are next to it
(`LICENSES.txt`), and the corresponding source of its GPL and LGPL code is attached to the GitHub
release of its tag, not committed, so that the repository stays small.

- [`hello/`](hello/README.md)
- [`node-24-alpine/`](node-24-alpine/README.md)

`tools/publish-test-image.ts` in the untainer repository writes this repository's content.
