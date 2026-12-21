# tigr_modelcache

**Status: local draft, not published.** This repository was created locally
for task F07 (TigrAI/TANN blueprint wave P1) because no `tigr_modelcache`
module exists anywhere in the ecosystem (confirmed absent in
`TigrClusterAI/work/discovery/P01-ecosystem.md`). It has not been pushed to
GitHub, no release exists, and `daomai install` was not run against it. See
`TigrClusterAI/work/discovery/F07-modelcache.md` for the full task report.

Generic content-addressed local cache: put/get by sha256 digest, atomic
resumable fetch (write-to-temp-then-atomic-commit), quota enforcement,
pin/refcount so an active lease is never evicted, and LRU eviction of the
rest. Matches docs/05-ecosystem.md's modelcache row: "generic immutable
artifact cache, pin/refcount, quota, eviction, atomic fetch ... generic model
descriptor not TANN semantics".

## Install

Not installable yet (local draft). For local development, `daomai run` and
`daomai build` resolve `tigr_modelcache` and its vendored dependencies
(`sha256`, `tigrfs`) from this repository's own `module/` folder — no
`daomai install` is required to run the tests below.

## Quick start

```tigr
from tigr_modelcache import ModelCache, MemStore

cache = ModelCache(MemStore(), quota_bytes=1 << 20)
digest = cache.put([1, 2, 3])
data = cache.get(digest)
```

Resumable fetch:

```tigr
handle = cache.begin_fetch(expected_digest)
cache.write_chunk(handle, chunk1)
cache.write_chunk(handle, chunk2)
cache.finish_fetch(expected_digest)   # verifies the digest, then commits atomically
```

Pin/refcount and eviction:

```tigr
cache.pin(digest)           # active lease: never evicted
cache.evict_candidates()    # COLD, unpinned, oldest last_access_ms first
cache.unpin(digest)
```

## Tests

```
daomai run tests/test_cache.tg
daomai build tests/test_cache.tg -o out/test_cache.exe --target windows-x64
out\test_cache.exe
```

Both print `ALL TESTS PASSED`.

## Dependencies

| Module | Real version checked | What this module uses it for |
|---|---|---|
| `tigr_sha256` | v0.4.0 (`E:\github\tigr_sha256\update.json`) | `sha256.sha256_hex(data)` for digest identity |
| `tigr_fs` | v0.2.3 (`E:\github\tigr_fs\update.json`) | pure path layout only (`tigrfs.path.join`/`clean`); see "Gaps" below for the real disk-I/O adapter |

Both are **vendored** under `module/` (real source copied verbatim from the
checkouts at `E:\github\tigr_sha256` and `E:\github\tigr_fs`, per
`docs/modules.md`'s documented manual-installation layout: "place the source
under `modules/` and keep its layout"), instead of fetched with
`daomai install`, because the task that created this repository was told not
to run `daomai install`. See `module/VENDORED.md` for exact provenance
(files copied, source version, license).

## CacheState mapping to contracts/v1/wire.md §5.1

`wire.md` says: "The generic artifact-cache states (`ABSENT`, `DOWNLOADING`,
`COLD`, `EVICTING`, `ERROR`) belong to modelcache (F07). The resident states
(`LOADING`, `WARM`, `HOT`) are given meaning by the worker and scheduler."

This module only ever sets those five states (`cache.CACHE_ABSENT` is
implicit: there is no entry) and never sets `LOADING`/`WARM`/`HOT`. The three
resident-state constants are exported anyway so a caller that stores a
worker-assigned state in the same field spells it exactly as `wire.md` does
(docs/01's `FETCHING` alias is rejected there; this module does not invent
one either).

This module's own cache key is a plain sha256 digest (`str`, 64 lowercase hex
characters, `common.md`'s `Digest` rule), not the full TANN `ArtifactKey`. A
caller holding an `ArtifactKey` or `ModelManifest` passes its
`weights_digest` field in here, per docs/05's "generic model descriptor not
TANN semantics".

## Gaps (stated plainly)

- **The real disk-backed `Store` is not implemented or executed.**
  `tigr_fs`'s actual file I/O (`write_atomic`, `rename_path`, `read_file`,
  `file_size`, `create_dir_all`, ...) lives in `tigrfs_windows.tg` /
  `tigrfs_linux.tg`, both of which call native code (`kernel32.dll` / libc)
  through `tigr_win32` (Windows) — and `tigrfs_windows.tg`'s own docstring
  says "Native builds only: `daomai build`; `daomai run` cannot call
  kernel32." Vendoring that adapter would also require vendoring the whole
  `tigr_win32` dependency, which was out of this task's scope. So the
  put/get/quota/pin/eviction *logic* above is real and tested against a real
  sha256 dependency, but the *disk* side of "atomic rename-based commit" is
  only designed, not run: `layout.tg` defines the real on-disk path shape
  (`objects/<aa>/<bb>/<digest>`, `tmp/<handle>`) using the real, vendored
  `tigrfs.path` join/clean rules, matching the exact `Store` contract
  `MemStore` already implements and `ModelCache` already tests against. A
  follow-up `fsstore.tg` extending `tigr_modelcache.store.Store` and calling
  `tigrfs_windows.write_file`/`rename_path`/`remove_file` (or the Linux
  adapter) at those paths is the integration point; it needs a native build
  and `tigr_fs` + `tigr_win32` actually installed to exercise.
- Quota accounting only counts committed (`COLD`) bytes; an in-flight
  `DOWNLOADING` fetch is not charged against quota until `finish_fetch`
  verifies and commits it. A pathological number of concurrent partial
  fetches could therefore grow unbounded on disk before quota ever sees
  them. Not addressed here: this module has no concept of a connection or
  fetch-count limit (that is `tigr_net`/the TigrClusterAI scheduler's job).
- No network fetch: per the task's constraint, only the local cache
  mechanics are implemented. `tigr_net` integration (actually transporting
  bytes into `write_chunk`) is a documented extension point, not code here.
- Eviction policy is strict LRU by `last_access_ms` among unpinned `COLD`
  entries. No size-weighted or frequency-based policy was asked for or
  built.
