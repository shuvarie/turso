# Vendored `turso_core` 0.8.4

This directory is a drop-in of the crates.io `turso_core` 0.8.4 source package
(from `turso_core-0.8.4.crate`, upstream release commit `72eafab83fee`), with
the patch below applied, kept on top of the fork's `main` as branch
`vendor/0.8.4`.

Upstream `main` here is the 0.9.0-pre line, which the crates.io `turso` 0.8.4
that shuvarie depends on cannot accept (`turso 0.8.4` requires
`turso_core ^0.8.4`), so the `core/` directory is pinned to the 0.8.4 release.
shuvarie consumes it through `[patch.crates-io] turso_core = { path =
"vendor/turso/core" }`; its `Cargo.toml` is the standalone (registry-normalized)
manifest, deliberately independent of the workspace here.

## The patch

Upstream commit `28972ff382` ("core/fts: call TursoVecInExt::new_in explicitly
so fts builds on nightly") removes the `#[cfg(not(nightly))]` import of
`TursoVecInExt` and calls the trait method through UFCS at the `DynVec`
construction site in `index_method/fts/directory.rs`. `main` already carries
it, the 0.8.4 release does not, and without it the crate fails to build with
the `fts` feature on a toolchain where `allocator_api` is stable:

```
expected `Global`, found `DynAllocator`
```

## Updating

When a released `turso_core` (and the `turso` version Toasty's driver accepts)
contains the fix, drop the shuvarie submodule and its `[patch]` block instead of
bumping this branch.
