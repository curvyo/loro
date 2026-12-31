# curvyo fork of Loro 1.21.4

Base: `loro-dev/loro` at `92e10ecd` (release of the Rust crates v1.21.4).
Branch `curvyo-1.21.4`, tags `curvyo-1.21.4-order.<n>` (1.21.3: branch `curvyo-1.21.3`).

Why: Loro writes several tables in the iteration order of a hash table. That order depends on
the target (wasm32 or 64-bit, and the hasher's seed), so the same history exported in a browser
and on a desktop gave different bytes. Curvyo promises the same stored bytes on every system
(its ADR `vtqk`, decision 16).

What changes:

- Map values, map-container state, `VersionVector`, `ImVersionVector`, `Frontiers` with more
  than one peer, the block export of a range, the JSON-updates order and `Serialize` for
  `LoroValue::Map` are written in key order (peer order for versions) instead of hash order.
  Eight files in `loro-common` and `loro-internal`.
- `lz4_flex/` is lz4_flex 0.11.6 as published, with one change in `src/block/hashtable.rs`: the
  match finder uses the 4-byte hash on every target. Upstream uses a 5-byte hash on 64-bit
  targets, so a compressed block over about 64 KB differed between wasm32 and native.
  `loro-kv-store` depends on this copy by path.

What does not change: the formats. Files and updates written by upstream 1.21.4 load here and
the other way round, with equal value and version; only the order of entries on the wire and
the choice of LZ4 matches differ.

The fork ends when upstream writes these tables in a fixed order and the compressor no longer
depends on the pointer width.
