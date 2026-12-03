# Method access

`consilience` reports published records and pilot results. Under The Consilience's
protect-first policy (3 December 2026, ruling R3), the method and code that
produce those records are withheld from this repository. They are available to
reviewers and collaborators on request.

This supersedes the earlier phase-1 note on this page: the measurement tool is no
longer kept fully runnable from source here. An earlier version of the
`consilience` package was released on PyPI under its then-current licence; that
release is unchanged. No new release is published under this policy.

## What is withheld

- the engine and command code (`src/consilience/`: compare, check, verify, the
  table and unit handling, the stress harness and its checks, the rule loader,
  the nanopublication exporter, the vocabulary builder and the string-to-IRI
  mapping, the agent, the API and the CLI, with the bundled packs, maps and
  rule-file examples);
- the rule-file format and the command and export how-to documents
  (`docs/RULES.md`, `docs/compare-table.md`, `docs/stress.md`, `docs/packs/`,
  `docs/NANOPUB.md`);
- the record templates and the review and agent configuration
  (`templates/`, `config/`);
- the record-building, candidate-building, vocabulary-writing and publishing
  scripts (`scripts/`), the agent-plugin integration (`integrations/`), the
  examples and the tests;
- the prepared-but-unpublished candidate records (`candidates/`), which carry the
  claim-card schema and the cross-theory axes, forks and decidability tags;
- the bioactivity study's raw data and working cache (`studies/`).

## What stays public here

- the published nanopublication records and their manifests (`live/`, `pilot/`,
  and the v1 archive in `archive/`), and the agent introduction
  (`agent/introduction.trig`);
- the vocabulary terms the published records resolve against (`vocab/cv.ttl`),
  with the grading and equivocation comments reduced to match the served
  vocabulary;
- the measurement vocabulary choices (`docs/VOCABULARY.md`), the pilot write-up
  (`PILOT.md`), the provenance, the changelog, the release notes and the
  licences.

## Commitment hash

The removed bundle for this pass (ruling R3) is committed to:

```
sha256 = 33457a035250cb18bf0a638ae4b99b11ed90344183eaa017bfa31852f38a8781
```

An earlier phase-1 pass removed the cross-theory prose from within
`docs/VOCABULARY.md`; that bundle is committed to
`sha256 = 35147ea0846a6ecf58cb5aa159ba17a53a6ee1ee90ae45f03369dd301c07f9f6`.

Each hash is SHA-256 over the sorted `path␠␠sha256(file)` list of the removed
files (two spaces between path and hash), the same form used across the other
Consilience repositories. The per-file lists are held privately in
`consilience-docs/docs/ip-protection/REMOVED_MANIFEST.md`. Anyone holding the
originals can recompute them and confirm exactly what was withheld.

## Contact

Anuja Khatri, anuja@theconsilience.io

Method details are available to reviewers and collaborators on request.
