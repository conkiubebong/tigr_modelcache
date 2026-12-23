# Vendored real dependencies (not fetched by `daomai install`)

This task was told to depend on `tigr_fs` and `tigr_sha256` rather than
reimplement them, and separately told not to run `daomai install`. Per
`docs/modules.md`'s documented manual-installation method ("place the source
under `modules/` and keep its layout"), the real source of both modules is
copied here verbatim (unmodified) from the checkouts the task was told to
read, under this project-local `module/` folder, which DaoMai's loader
searches first.

| Vendored here | From | Real version (its own `update.json`) | Files | Why these files |
|---|---|---|---|---|
| `module/sha2/` | `E:\github\tigr_sha256\sha2\` | v0.4.1 | `__init__.tg`, `_core256.tg`, `_core512.tg`, `_hasher.tg` | `sha256`'s own package imports all four (streaming `Hasher`, both SHA-2 widths) |
| `module/sha256/` | `E:\github\tigr_sha256\sha256\` | v0.4.1 | `__init__.tg`, `LICENSE-MIT`, `LICENSE-APACHE` | the public import name this task uses (`sha256.sha256_hex`) |
| `module/tigrfs/` | `E:\github\tigr_fs\tigrfs\` | v0.2.3 | `types.tg`, `LICENSE-MIT`, `LICENSE-APACHE` | the pure, no-OS-call part of `tigr_fs`, used for native adapter type declarations. The unchanged path helpers live at `tigr_modelcache/_path.tg` so installed consumers resolve them within the package. `walk.tg` and `rustpath.tg` are not vendored: nothing here calls them. |

**Not vendored**, and why: `tigrfs_windows.tg` / `tigrfs_linux.tg` (the real
disk-I/O adapters) and their dependency `tigr_win32` are not copied here.
The optional native `FsStore` resolves these modules from external checkout
paths. See the README for target-specific commands and tested revisions.

No file here was edited; this is a byte-for-byte copy taken on 2026-12-21; `module/sha2/` was re-copied from the `v0.4.1` tag on 2026-12-24.
If `tigr_sha256` or `tigr_fs` publish a real release, re-vendoring (or, once
this repository is itself published, switching to `daomai install`) should
re-copy from the new `update.json`-pinned source, not patch these copies in
place.

The path helpers are ports of Go `path/filepath` and Rust `std::path`; their notices are in `tigr_modelcache/LICENSE-UPSTREAM`.
