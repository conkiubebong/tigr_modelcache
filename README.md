# tigr_modelcache

## Package install

```sh
daomai install tigr_sha256-0.4.1 tigr_modelcache-0.1.2
```

Use DaoMai 0.2.36 for the verified source and native x64 smoke checks. Set
DAOMAI_GITHUB_AUTH to a GitHub Authorization header for the private packages.

Optional adapters use the explicitly documented sibling source checkouts.

Generic content-addressed local cache: put/get by sha256 digest, atomic
resumable fetch (write-to-temp-then-atomic-commit), quota enforcement,
pin/refcount so an active lease is never evicted, and LRU eviction of the
rest. Matches docs/05-ecosystem.md's modelcache row: "generic immutable
artifact cache, pin/refcount, quota, eviction, atomic fetch ... generic model
descriptor not TANN semantics".

## Install

For local development, DaoMai resolves the package from this checkout and
its vendored SHA-256 from `module/`. The native
disk adapter additionally uses the sibling checkouts listed below.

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

Keep the returned handle when a transfer reconnects. A second writer for the
same digest receives `RESOURCE_BUSY`. Check `contains(digest)` before
starting a transfer. `pending_bytes()` reports partial bytes. Committed and
partial bytes share the quota, and a rejected chunk leaves the existing
transfer available for retry or abort.

For native disk storage use a private, dedicated directory with one
serialized cache owner. Create the cache with the same quota and object
limit. Use `modelcache-linux` for a Linux build.

```tigr
from tigr_modelcache import ModelCache
from tigr_modelcache.fsstore import FsStore

cache = ModelCache(FsStore("cache", 1 << 20), 1 << 20)
digest = cache.put([1, 2, 3])
data = cache.get(digest)
```

`FsStore` publishes by rename within the cache directory. Opening a new cache
on that directory removes abandoned fetch files and restores committed object
sizes. New leases and LRU order are tracked in the current process. Reads
check the digest. An operator can evict a corrupt object after releasing its
leases and refetch it.

Pin/refcount and eviction:

```tigr
cache.pin(digest)           # active lease: never evicted
cache.evict_candidates()    # COLD, unpinned, oldest last_access_ms first
cache.unpin(digest)
```

## Tests

```powershell
$runtime = Split-Path (Get-Command daomai).Source
New-Item -ItemType Directory -Path out -Force | Out-Null
daomai run tests/test_cache.tg --path $runtime --strict --no-cache
daomai build tests/test_cache.tg --path $runtime --strict --no-cache --target windows-x64 -o out/test_cache.exe
./out/test_cache.exe
daomai build tests/test_cache.tg --path $runtime --strict --no-cache --target linux-x64 -o out/test-cache-linux
```

Run `out/test-cache-linux` on Linux. Each run prints `ALL TESTS PASSED`.

The leak gate builds `tests/leak_driver.tg` with `--strict --mem-stats`; the live
block count must be the same after 1 and 100 rounds.

For the native disk tests supply checkouts of `tigr_fs` and, on Windows,
`tigr_win32`. These commands assume sibling repositories.

```powershell
daomai build tests/test_fsstore.tg --path $runtime --path ../tigr_fs --path ../tigr_win32 --strict --no-cache --target windows-x64 -o out/test_fsstore.exe
./out/test_fsstore.exe
daomai build tests/test_fsstore.tg --path $runtime --path ../tigr_fs --features modelcache-linux --strict --no-cache --target linux-x64 -o out/test-fsstore-linux
```

Run `out/test-fsstore-linux` on Linux. Both native disk tests print
`DISK CACHE TESTS PASSED`. The disk adapter requires a native build. The
memory and disk gates use DaoMai 0.2.36 and the source revisions below.

## Dependencies

| Module | Real version checked | What this module uses it for |
|---|---|---|
| `tigr_sha256` | v0.4.1 | `sha256.sha256_hex(data)` for digest identity |
| `tigr_fs` | v0.2.3 and native checkout `b8597a89aa29c0b1ddeb7b87bdc5dbd9b631f228` | vendored pure path helpers and external native filesystem adapter |
| `tigr_win32` | native checkout `90d8acd0e407d677836f4d801232ac971f5b5856` | native Windows dependency of `tigr_fs` |

SHA-256 and pure filesystem helpers are **vendored** under `module/` (source copied verbatim from the
checkouts at `E:\github\tigr_sha256` and `E:\github\tigr_fs`, per
`docs/modules.md`'s documented manual-installation layout: "place the source
under `modules/` and keep its layout"), instead of fetched with
`daomai install`, because the task that created this repository was told not
to run `daomai install`. The vendored SHA-2 sources are from `tigr_sha256` v0.4.1; v0.4.0 leaks
memory on every hash in native builds. See `module/VENDORED.md` for exact provenance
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

Rename makes publication atomic for local readers. Persistence after power
loss and synchronization between multiple owners require additional filesystem
support. Callers supply the transport and bound the number of concurrent
fetches. The current byte-list API materializes a whole artifact when it is
verified or returned.
