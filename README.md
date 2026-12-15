# Transparency Metadata Endorsements and Appraisal Claims for Remote Attestation (TMIF)

This repository holds the working source for the Internet-Draft **`draft-laurie-rats-tmif`**, developed for discussion in the IETF [Remote ATtestation ProcedureS (RATS)](https://datatracker.ietf.org/wg/rats/about/) Working Group.

* **IETF Datatracker:** https://datatracker.ietf.org/doc/draft-laurie-rats-tmif/
* **Mailing List:** [rats@ietf.org](mailto:rats@ietf.org) ([Archive](https://mailarchive.ietf.org/arch/browse/rats/))
* **Companion SCITT Profile Draft:** [AMathur20/draft-laurie-scitt-tmif-profile](https://github.com/AMathur20/draft-laurie-scitt-tmif-profile) ([Datatracker](https://datatracker.ietf.org/doc/draft-laurie-scitt-tmif-profile/))
* **Draft Source:** [`draft-laurie-rats-tmif.md`](./draft-laurie-rats-tmif.md)

## Scope

`draft-laurie-rats-tmif` specifies the RATS information model for component and system transparency:

* A **5-Dimension Transparency Vector** (`log_assurance`, `artifact_visibility`, `disclosure_timing`, `refval_reproducibility`, `verification_rigor`), strictly monotonic Build-Layer derived tiers (`L0`-`L5`), and an orthogonal **Record-Layer Replay Tier** (`record-replay-tier`).
* Dual JSON/CBOR CDDL extensions for **CoRIM** (`CoMID Measurement Values Map`), **EAR** (`ear+cwt` and `ear+jwt` with per-dimension and weakest-link `verification_basis`), and standalone **CMW** endorsements (`application/tmif+cbor`, `application/tmif+json`).
* Verifier Appraisal Policy rules for heterogeneous multi-node TCBs, foundational TCB opacity propagation, and federated remote services.

## Contributing & IETF Note Well

Issues and pull requests are welcome for design discussions, CDDL checks, interoperability reports, and editorial improvements. Working Group consensus decisions take place on the [rats@ietf.org](mailto:rats@ietf.org) mailing list.

> **IETF Note Well:** Any submission to this repository (including issues, comments, pull requests, and test vectors) is an IETF Contribution covered by the [IETF Note Well](https://www.ietf.org/about/note-well/) (RFC 8179, RFC 5378, RFC 8874). See [`CONTRIBUTING.md`](./CONTRIBUTING.md) before opening an issue or pull request.

## Building Locally

The draft is authored in [`kramdown-rfc`](https://github.com/cabo/kramdown-rfc) (v3 XML):

```bash
kramdown-rfc draft-laurie-rats-tmif.md > draft-laurie-rats-tmif.xml
xml2rfc --text --html draft-laurie-rats-tmif.xml
idnits draft-laurie-rats-tmif.txt
```

## Early Implementations & Conformance Resources

* **GRASP Claimant & Evaluator (CodeTonight):** https://github.com/CodeTonight-SA/grasp/blob/main/docs/tmif.md (Apache-2.0 Evaluator & vectors in `docs/tmif/vectors`)
* **Companion SCITT Profile & Cross-Draft Audit Suites:** See [AMathur20/draft-laurie-scitt-tmif-profile](https://github.com/AMathur20/draft-laurie-scitt-tmif-profile)
