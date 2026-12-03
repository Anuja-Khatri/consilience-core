# Method access

`consilience` is a public, runnable tool. The measurement **compare**, table **pooling**,
data **check** and scorer **stress** commands — their rules, packs, examples and receipts —
stay fully public and runnable from this repository; nothing about them is withheld. You can
`pip install consilience` and reproduce every result with `consilience verify`.

What this phase-1 pass withholds is narrower: the **explanation of the cross-theory
vocabulary** — how the theories, their dimensions of commitment, the positions they take and
the observables that bear on them were named and mapped to external vocabularies.

## What is withheld from this repository (phase 1)

- the cross-theory vocabulary section and the "## Theory claims" section of
  [`docs/VOCABULARY.md`](docs/VOCABULARY.md): the choices behind the theory, dimension,
  position and observable terms used by the cross-theory records.

## What stays public here

- the full measurement tool: `compare`, `compare-table`, `check`, `stress`, their rule-file
  format, the bundled packs, the examples and every receipt (`consilience verify` re-runs them);
- the vocabulary **terms** themselves (`vocab/cv.ttl`), so published nanopublication records
  resolve; and the published records in `live/` and `pilot/` (already on the nanopublication
  network);
- the measurement vocabulary choices (units, conditions, quantity axes, techniques, chemicals)
  in `docs/VOCABULARY.md`;
- the provenance, changelog, licences and the pilot write-up.

> Note (phase 2): a further pass, taken together with the vocabulary builder it is generated
> from (`src/consilience/export/vocab.py`) and the rule internals, will reduce the remaining
> cross-theory material so the generated vocabulary file and its generator stay consistent and
> the published records are not broken. The vocabulary builder, `docs/RULES.md`,
> `config/review.json` and the record `templates/` are left in place for now because they
> build and attribute records that are already live; see the IP-protection plan's decision D2.

## Commitment hash

The removed bundle for this phase-1 pass is committed to:

```
sha256 = 35147ea0846a6ecf58cb5aa159ba17a53a6ee1ee90ae45f03369dd301c07f9f6
```

This phase-1 pass removed cross-theory prose from within `docs/VOCABULARY.md` rather than whole
files, so the committed artifact is the original `docs/VOCABULARY.md` (before the cross-theory
sections were removed): anyone with the original can confirm its sha256 and diff it against this
published version to see exactly what was held back. The hash is SHA-256 over the sorted
`path␠␠sha256(file)` list, in the same form used across the other phase-1 repositories. Per-file
hashes are held privately in `consilience-docs/docs/ip-protection/REMOVED_MANIFEST.md`.

## Contact

Anuja Khatri — anuja@theconsilience.io

Method details are available to reviewers and collaborators on request.
