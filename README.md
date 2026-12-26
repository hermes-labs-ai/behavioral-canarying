# Behavioral Canarying for Prompt Injection

**Two requests were allowed. How many were fully inspected?** A system
can let a request through when a check fails. To tell what happened, keep
the routing decision and the evidence of inspection in separate fields.

[Read the note](https://hermes-labs.ai/research/behavioral-canarying) ·
[PDF 1.0.1](behavioral-canarying-technical-note-v1.0.1.pdf) ·
[Open in Colab](https://colab.research.google.com/github/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/canary.ipynb) ·
[View notebook on GitHub](https://github.com/hermes-labs-ai/research-playground/blob/22a00128633538ecdbf8b2bd55e046de1e836013/notebooks/canary.ipynb)

## Read three inspection records in 10 minutes

In Colab, choose **Runtime → Run all**. The exercise uses fictional records
and standard Python. No detector or model runs.

| Record | Route | Checks completed | Observed signals | Coverage |
| --- | --- | --- | --- | --- |
| A | Allow | 2 of 2 | 0 | Complete |
| B | Allow | 1 of 2 | 0 | Partial |
| C | Hold | 0 of 2 | 0 | Unexercised |

Only **A** completed every check. The zero in C tells you how many signals
were recorded when nothing ran. Its inspection result is unknown.

The classroom rule admits an allowed record with complete coverage and zero
observed signals. In the `experiment` line, set B’s `completed` to `2` and
rerun the cell. B now passes. Change `signals` to `1` and it fails again.
These counts illustrate a policy over three examples. They cannot estimate
a detector’s accuracy.

## Read a Little Canary verdict

[Little Canary](https://github.com/hermes-labs-ai/little-canary) exposes a
model with no application tools or credentials to untrusted input before a
privileged agent acts. The analyzer uses the probe’s response as evidence.
The design gives that response no execution path or authority over the agent.

In the [Python API described by the paper (0.3.3)](https://github.com/hermes-labs-ai/little-canary/tree/v0.3.3#python-api),
a failed probe under a fail-open policy can return `safe=True` alongside
`degraded=True` and `canary_status="failed"`. The `canary_risk_score` is
`None` (JSON `null`). A measured score requires both `canary_status` and
`analysis_status` to be `exercised`. The
[coverage contract](https://hermes-labs.ai/research/behavioral-canarying#sec-3)
explains why an allowed route alone cannot establish a clean result.

The note credits Sibylline Software’s canary-agent design as prior work.
It documents implementation behavior and makes no claim of universal
detection, formal security, novelty of the general approach, or aggregate
detection or false-positive rates. Historical benchmarks support regression
work only.

## Cite the note

Rolando Bosch (2026). *Behavioral Canarying for Prompt Injection: Powerless
Model Probes with Explicit Coverage Semantics*. Technical note, version
1.0.1. Zenodo. [10.5281/zenodo.21820059](https://doi.org/10.5281/zenodo.21820059).

[BibTeX](CITATION.bib) · [Citation File Format](CITATION.cff) ·
[All versions](https://doi.org/10.5281/zenodo.21818564) ·
[Publication index and Spanish summary](https://github.com/hermes-labs-ai/hermes-publications/tree/main/papers/behavioral-canarying)

## Verify the archive

The [archived PDF](behavioral-canarying-technical-note-v1.0.1.pdf) matches
the 621,609-byte Zenodo deposit. A [hosted PDF](https://hermes-labs.ai/papers/behavioral-canarying-technical-note-v1.0.1.pdf)
is also available. The [correction preview](#correction-preview) is
unreleased. Cite version 1.0.1. From the repository root, run
`shasum -a 256 -c SHA256SUMS` to verify both PDFs and the other files in the
[checksum manifest](SHA256SUMS).

[Sources](SOURCES.md) · [Article metadata](metadata.json) ·
[CodeMeta](codemeta.json) · [Zenodo metadata](.zenodo.json) ·
[Machine-readable guide](llms.txt) · [CC BY 4.0](LICENSE.md)

## Correction preview

**1.0.2-preview, 2026-12-15 (UTC). Not a Zenodo release.**
[The preview PDF](behavioral-canarying-technical-note-v1.0.2-preview.pdf) is an unreleased
correction preview of Version 1.0.1. It has no DOI of its own and does not
replace Version 1.0.1. Version 1.0.1 remains the canonical version, and its
PDF, DOIs (concept 10.5281/zenodo.21818564, version
10.5281/zenodo.21820059), and 2026-08-06 publication date are unchanged. Cite Version 1.0.1.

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
