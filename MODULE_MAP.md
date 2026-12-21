# Module map

Public API and dependency map for **tigr_modelcache** (local draft, not
published — see README.md).

## Capabilities

Import name: `tigr_modelcache`. No install step today; `module/` (vendored
`sha256`/`sha2`/`tigrfs`) plus this package root are resolved directly by
DaoMai's project-local search path. Tested on Windows x64 only
(`daomai run` and native `daomai build --target windows-x64`); not attempted
on any other target.

## Source ownership

| File | Owns |
| --- | --- |
| `tigr_modelcache/layout.tg` | on-disk path shape (`objects/<aa>/<bb>/<digest>`, `tmp/<handle>`), digest format validation |
| `tigr_modelcache/store.tg` | the `Store` contract (base class), `MemStore` (in-memory, tested) |
| `tigr_modelcache/cache.tg` | `ModelCache`, `CacheEntry`, `CacheStats`, the `CACHE_*` state constants |
| `tigr_modelcache/__init__.tg` | public re-exports |

## Public API

- `tigr_modelcache` — `ModelCache`, `CacheEntry`, `CacheStats`, `MemStore`, `is_valid_digest`, `object_path`, `tmp_path`, `CACHE_ABSENT`, `CACHE_DOWNLOADING`, `CACHE_COLD`, `CACHE_EVICTING`, `CACHE_ERROR`, `CACHE_LOADING`, `CACHE_WARM`, `CACHE_HOT`
- `ModelCache` — `put(data) -> digest`, `get(digest) -> data`, `begin_fetch(digest) -> handle`, `write_chunk(handle, chunk)`, `finish_fetch(digest) -> digest`, `abort_fetch(digest)`, `pin(digest)`, `unpin(digest)`, `refcount(digest) -> int`, `evict_candidates() -> list[digest]`, `evict(digest)`, `contains(digest) -> bool`, `state_of(digest) -> str`, `total_bytes() -> int`, `stats() -> CacheStats`

## Dependencies

- `tigr_modelcache.cache` -> `sha256` (vendored, real `tigr_sha256` v0.4.0), `tigr_modelcache.layout`, `tigr_modelcache.store`
- `tigr_modelcache.layout` -> `tigrfs.path` (vendored, real `tigr_fs` v0.2.3, pure part only)
- `tigr_modelcache.store` -> none
- Declared but not imported by any module here: real disk I/O (`tigrfs_windows`/`tigrfs_linux`, `tigr_win32`) — see README.md "Gaps" and `module/VENDORED.md`.
