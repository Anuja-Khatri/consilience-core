# consilience

An engine for measurements and their records: it compares numbers from
different labs, papers and runs with their units and conditions, checks tables of
data against written limits, and publishes the results it has produced as signed,
citable records.

> **Method and code.** The engine and command code, the rule-file and export
> formats, the record and candidate builders, the vocabulary writer, the agent
> integration, the examples and the tests are withheld under The Consilience's
> protect-first policy (3 December 2026, ruling R3). They are available to
> reviewers and collaborators on request: email anuja@theconsilience.io. See
> [`METHOD_ACCESS.md`](METHOD_ACCESS.md).

## At a glance

- **What it does:** it compares two measurements once units, tolerances and
  measurement conditions are taken into account; checks which rows of a data table
  break written limits; pools records that may be combined and names why the others
  may not; and stress-checks scoring code before an optimiser is run against it.
  Every verdict is produced by fixed code and calls no language model, and every result
  carries a receipt that reproduces it.
- **Why it matters:** numbers from different labs, papers and runs get compared by
  hand, and units or conditions get lost on the way. A checker that guesses is worse
  than none, so this one refuses with a named reason whenever it cannot read
  something exactly.
- **Where it has been used:** it is the engine under
  [consilience-benchmarks](https://github.com/Anuja-Khatri/consilience-benchmarks)
  (scorers from Google DeepMind's AlphaEvolve repositories and open versions of it)
  and [consilience-judge-check](https://github.com/Anuja-Khatri/consilience-judge-check)
  (Perplexity's DRACO benchmark).

Part of [The Consilience](https://theconsilience.io), an independent research program on
cross-field scientific discovery. All public repos: [github.com/Anuja-Khatri](https://github.com/Anuja-Khatri).

## Published records

This repository holds the Consilience records that have been published as
nanopublications (signed, citable RDF statements), together with their manifests:

- the live records and their manifest ([`live/`](live));
- the pilot records ([`pilot/`](pilot)), written up in [PILOT.md](PILOT.md);
- the v1 archive ([`archive/`](archive));
- the agent introduction ([`agent/introduction.trig`](agent/introduction.trig)).

The records resolve against a cross-theory vocabulary. The vocabulary terms the
published records use are in [`vocab/cv.ttl`](vocab/cv.ttl), and the measurement
vocabulary choices are described in [docs/VOCABULARY.md](docs/VOCABULARY.md). The
explanation of how the theory, dimension, position and observable terms were chosen
is withheld; the terms and the published records themselves remain.

## Provenance and changes

What was adapted from other Consilience repositories, and from which commit, is in
[PROVENANCE.md](PROVENANCE.md). Changes are in [CHANGELOG.md](CHANGELOG.md), and the
release notes are in [docs/RELEASE.md](docs/RELEASE.md).

An earlier version of the `consilience` package was released on PyPI under its
then-current licence; that release is unchanged. No new release is published under
the protect-first policy.

## Licence

Code: copyright (c) 2026 Anuja Khatri, all rights reserved. Earlier versions were
released under their stated licences; those releases are unchanged. For permission,
contact anuja@theconsilience.io. See [LICENSE](LICENSE).

The published records and the vocabulary remain under CC BY 4.0
([LICENSE-DATA](LICENSE-DATA)).

## Method access

Method details are available to reviewers and collaborators on request:
Anuja Khatri, anuja@theconsilience.io. See [METHOD_ACCESS.md](METHOD_ACCESS.md).
