# Changelog

A high-level release history. The command behaviour, options, verdict rules and receipt
formats are part of the withheld method (see [METHOD_ACCESS.md](METHOD_ACCESS.md)). An
earlier version of the package was released on PyPI under its then-current licence; that
release is unchanged. No new release is published under the protect-first policy.

## [0.3.0] - 2026-11-21

The first release since 0.1.0. It includes everything in 0.2.0 and 0.1.1 below, which were
never released on their own.

### Added
- **`consilience stress`**: stress-check a scoring function before an optimiser runs against
  it (install with the `[stress]` extra).
- An **agent plugin** for the stress-check.
- A **benchmark** for the stress-check, now in
  [consilience-benchmarks](https://github.com/Anuja-Khatri/consilience-benchmarks)
  (`evaluator-stress/`).

## [0.2.0] - not released on its own (included in 0.3.0)

### Added
- **`compare-table`**: which records of a table may be pooled, and whether they agree.
- **Log-scale comparison** for `compare` and `compare-table`.
- Further **pack options**, **column maps**, and the `bioactivity` and `pka` packs.
- An **agent plugin** that runs a check after an agent fetches data, and a preregistered
  study (now in consilience-benchmarks, `pooling-2026/`).

## [0.1.1] - not released on its own (included in 0.3.0)

Closes the gaps found when 0.1.0 was used in a real study (the WP5 run audit).

### Added
- Wider unit and one-sided-bound handling.

### Changed
- Stated precision is taken into account by default.

## [0.1.0] - 2026-11-17

First public release on PyPI.

### Added
- `consilience compare`, `consilience check` and `consilience verify`, and the Python API.
- Domain packs (`--pack`), including the `electrochemistry` pack ported from the
  comparability rules of consilience-ledger (see PROVENANCE.md).
- A strict number-and-unit parsing module used throughout.
- `consilience examples`, `consilience packs`, `consilience version`.

### Changed
- The nanopublication exporter became an optional extra (`consilience[nanopub]`).
