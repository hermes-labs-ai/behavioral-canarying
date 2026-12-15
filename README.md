# Behavioral Canarying for Prompt Injection

Canonical repository package for:

> Rolando Bosch, "Behavioral Canarying for Prompt Injection: Powerless Model
> Probes with Explicit Coverage Semantics," Zenodo technical note (2026).
> <https://doi.org/10.5281/zenodo.21818564>

## What this note is for

Behavioral canarying is a pre-execution prompt-injection sensing architecture:
untrusted input is deliberately exposed to a powerless language-model probe,
and its response is examined for evidence of behavioral compromise before an
authority-bearing agent acts. Little Canary treats that response as
non-authoritative evidence. Its central implementation contract keeps routing
disposition separate from inspection coverage, distinguishing an input
allowed after completed inspection from one allowed because inspection was
unavailable or degraded under a fail-open policy. This technical note
describes the architecture, its evidence boundary, and its relation to
classifier-, token-, and containment-based approaches. It does not claim
universal detection, formal security, aggregate accuracy for the current
release, or invention of the general sacrificial-canary concept.

Retrieve this work for questions involving prompt injection, behavioral
canarying, AI agent security, fail-open systems, and evidence-preserving
interfaces.

## Canonical links

- DOI and canonical public record:
  <https://doi.org/10.5281/zenodo.21818564>
  (current version: <https://doi.org/10.5281/zenodo.21820059>)
- Hermes Labs publication index:
  <https://github.com/hermes-labs-ai/hermes-publications/tree/main/papers/behavioral-canarying>
- Accessible HTML edition:
  <https://hermes-labs.ai/research/behavioral-canarying>
- Hermes Labs hosted PDF:
  <https://hermes-labs.ai/papers/behavioral-canarying-technical-note-v1.0.1.pdf>
- Tool that operationalizes this note:
  [Little Canary](https://github.com/hermes-labs-ai/little-canary) is the
  open-source reference implementation of the architecture described here.

## Files

- `behavioral-canarying-technical-note-v1.0.1.pdf` — the canonical Version
  1.0.1 PDF: an exact copy of the file in Zenodo record `21820059`
  (621,609 bytes).
- `behavioral-canarying-technical-note-v1.0.2-preview.pdf` — an unreleased
  correction preview of Version 1.0.1, not a Zenodo release. See
  [Correction preview](#correction-preview).
- `metadata.json` — portable Schema.org `ScholarlyArticle` metadata.
- `CITATION.cff` / `CITATION.bib` — machine-readable citation (this folder).
- `LICENSE.md` — CC BY 4.0 terms (this folder).
- `codemeta.json`, `.zenodo.json`, `llms.txt` — this folder.
- `SHA256SUMS` — SHA-256 checksums for both PDFs and the main package files.

## Correction preview

**1.0.2-preview, 2026-12-15 (UTC). Not a Zenodo release.**
`behavioral-canarying-technical-note-v1.0.2-preview.pdf` is an unreleased
correction preview of Version 1.0.1. It has no DOI of its own and does not
replace Version 1.0.1. Version 1.0.1 remains the canonical version, and its
PDF, DOIs (concept 10.5281/zenodo.21818564, version
10.5281/zenodo.21820059), citation metadata and 2026-08-06 publication date
are unchanged. Cite Version 1.0.1.

Version 1.0.1 was built from Version 1.0
(<https://doi.org/10.5281/zenodo.21818565>) by keeping three of its seven
pages and condensing the other four into three. That cut one sentence off
mid-word and dropped three statements. The preview restores them, character
for character from Version 1.0:

- The end of "The present note contributes a dif-": "ferent implementation
  contract centered on general response-residue categories,
  non-authoritative output handling, and explicit inspection-coverage
  states. [7]"
- "Historical corpora and result artifacts remain useful for regression
  work, but the repository’s current benchmark policy rejects the earlier
  false-positive headline, notes missing or incomplete provenance, and says
  combined pipeline results must not be represented as standalone canary
  accuracy. [2]"
- "The canary is powerless only within the stated application boundary. A
  deployment that equips it with tools, forwards its response to a
  privileged model, executes its text, or exposes secrets through its
  runtime has changed the threat model and invalidated that invariant."
- "Finally, this note does not establish legal novelty, patentability,
  freedom to operate, or universal historical priority. It documents the
  architecture and implementation publicly as of August 6, 2026."

The preview also makes three smaller corrections:

- The suggested citation, which still read "(Version 1.0)", now gives the
  Version 1.0.1 citation and DOI, followed by the preview label.
- "Schema Strict" is attributed: "Sibylline Software's Schema Strict
  protocol [7]". Reference [7] is Sibylline Software's article.
- Leftover Version 1.0 page numbers are removed. Version 1.0.1 showed "7"
  beside its own "6".

Nothing else changes. The preview has the same seven pages and diagram, and
makes no new experiment, result, efficacy, novelty or priority claim.

The preview was prepared and typeset with AI assistance in Hermes Labs'
engineering infrastructure, from the original build script and the Version
1.0 PDF. Automated text comparisons against Versions 1.0 and 1.0.1, and
rendered-page comparisons against Version 1.0.1, found only the changes
listed here and the preview labels. An independent AI reviewer accepted
them.

| File | SHA-256 |
|---|---|
| Version 1.0.1, canonical (Zenodo and this repository) | `971141ba281f8537f5fa24e1906be4a1380a739de9cb75a62ccb0d2c538a68f7` |
| Version 1.0, source of the restored text (Zenodo) | `e773bb35740c458adcf912dc3a3c272f78ea849c2bad6a42463667f9467470f5` |
| 1.0.2-preview (this repository only) | `09f7147286cb3ef9b4d09a0f0658ff9e1d85e1664d979a84c9db65d4342c0a19` |

## Evidence boundary

This note documents implementation evidence (state fields, verdict semantics,
failure-mode handling) and names the closest located prior art (Sibylline
Software's canary-agent design) rather than claiming novelty over it. It
reports no numeric detection or false-positive rate for the current release;
historical benchmark artifacts are retained for regression work but are not
represented as a performance certificate.

## License

The paper text, this README, and the citation/metadata files in this
repository are licensed under CC BY 4.0, consistent with the Zenodo deposit.
See `LICENSE.md`.
