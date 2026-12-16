---
title: "Transparency Metadata Endorsements and Appraisal Claims for Remote Attestation (TMIF)"
abbrev: "RATS-TMIF"
category: info

docname: draft-laurie-rats-tmif-01
submissiontype: IETF
number:
date: 2026-12-15
consensus: true
v: 3
replaces: draft-laurie-tmif

venue:
  group: "Remote ATtestation ProcedureS (RATS)"
  mail: "rats@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/rats/"
  repo: "AMathur20/draft-laurie-rats-tmif"

author:
 - ins: B. Laurie
   name: Ben Laurie
   organization: Google LLC
   email: benl@google.com
 - ins: A. Mathur
   name: Ankur Mathur
   organization: Google LLC
   email: ankurmathur@google.com
 - ins: T. Santoro
   name: Tiziano Santoro
   organization: Google LLC
   email: tzn@google.com
 - ins: P. Anthonysamy
   name: Pauline Anthonysamy
   organization: Google LLC
   email: anthonysp@google.com
 - ins: S. de Haas
   name: Sarah de Haas
   organization: Google LLC
   email: dehaass@google.com

normative:
  RFC2119:
  RFC3339:
  RFC4648:
  RFC7515:
  RFC7516:
  RFC8174:
  RFC8259:
  RFC8610:
  RFC8949:
  RFC9052:
  RFC9054:
  RFC9266:
  RFC9334:
  RFC9846:
  RFC9999:
  I-D.ietf-rats-corim:
  I-D.ietf-rats-ear:
  I-D.ietf-rats-ar4si:

informative:
  RFC6962:
  RFC7519:
  RFC7638:
  RFC7942:
  RFC8392:
  RFC8417:
  RFC9679:
  RFC9942:
  RFC9943:
  I-D.laurie-scitt-tmif-profile:
    title: "A SCITT Profile for Falsifiable System Transparency and Software Provenance"
    author:
      - ins: B. Laurie
      - ins: A. Mathur
      - ins: T. Santoro
      - ins: P. Anthonysamy
      - ins: S. de Haas
    date: 2026-12
  ISO15408:
    title: "Information security, cybersecurity and privacy protection - Evaluation criteria for IT security (Common Criteria)"
    author:
      - org: ISO/IEC
    date: 2022
    seriesinfo:
      ISO/IEC: "15408-1:2022"
  NIST-TCB:
    title: "Glossary: Trusted Computing Base (TCB)"
    author:
      - org: National Institute of Standards and Technology (NIST)
    target: https://csrc.nist.gov/glossary/term/trusted_computing_base
    date: 2026
---

--- abstract

Remote Attestation Procedures (RATS) enable a Verifier to appraise Evidence about an Attester's hardware and runtime software measurements against Reference Values and Endorsements. However, matching cryptographic binary digests proves only *what* code is executing-not *how* transparent, inspectable, reproducibly built, or falsifiable each component of a heterogeneous Trusted Computing Base (TCB) is, nor which system-level privacy and security threats those components mitigate.

This document specifies the Transparency Metadata Interchange Format (TMIF) data model and RATS entity procedures. It defines a multi-dimensional Transparency Claim Vector (covering both build-time software provenance and runtime behavioral record chains), Concise Data Definition Language (CDDL) extensions for Concise Reference Integrity Manifests (CoRIM) and EAT Attestation Results (EAR), a standalone Conceptual Message Wrapper (CMW) Endorsement representation, and Verifier Appraisal Policy rules for heterogeneous multi-component systems. Supply-chain transparency log operations, multi-party witness quorums, and artifact registration procedures are specified separately in a companion Supply Chain Integrity, Transparency, and Trust (SCITT) profile.

--- middle

# Introduction

As distributed confidential computing environments, autonomous AI agents, and cloud-assisted AI services proliferate, client devices and enterprise gateways increasingly transmit sensitive user context to remote infrastructure. Before a Relying Party (for example, a mobile operating system egress gateway on a user's handset) releases sensitive data to a remote service, it must verify two complementary properties:

1. **Runtime Attestation Integrity**: Cryptographic proof via RATS Evidence {{RFC9334}}-comprising hardware Trusted Execution Environment (TEE) quotes and runtime measurement event logs-that the remote environment is genuine and executing expected binary digests.
2. **Component Transparency and Falsifiability**: Structured assurance of *how* inspectable and falsifiable those expected binaries, TCB layers, and runtime behavioral records are-such as whether a component's reference measurements were independently reproduced from open-source code, whether a deployed agent's decision/action record chain is committed to an externally anchored Merkle root for deterministic replay, whether code was evaluated by an accredited third-party lab under embargo, or whether the underlying VM firmware and hardware TCB are themselves transparent or opaque.

Runtime Evidence and Reference Values alone satisfy only the first requirement. Without standardized transparency metadata bound into the RATS appraisal pipeline, providers communicate system privacy and transparency claims through unstructured prose whitepapers that neither a RATS Verifier nor a Relying Party can automatically appraise.

## Scope and Relationship to SCITT

Following feedback in the IETF RATS Working Group, the original TMIF specification (`draft-laurie-tmif-02`) has been split into two orthogonal specifications along the architectural boundary between RATS {{RFC9334}} and Supply Chain Integrity, Transparency, and Trust (SCITT) {{RFC9943}}:

* **This Document (RATS Scope)**: Specifies only the RATS information model (the multi-dimensional Transparency Vector and threat-mitigation endorsement claims), bindings to CoRIM {{I-D.ietf-rats-corim}}, CMW {{RFC9999}}, and EAR {{I-D.ietf-rats-ear}} / AR4SI {{I-D.ietf-rats-ar4si}}, trust relationships across RATS roles (`Attester`, `Endorser`, `Reference Value Provider`, `Verifier`, `Relying Party`), and Verifier Appraisal Policy considerations over heterogeneous TCB stacks.
* **Companion SCITT Profile ({{I-D.laurie-scitt-tmif-profile}})**: Specifies how software builders, runtime record-chain operators, independent rebuilders/replay verifiers, and third-party auditors register supply-chain provenance statements, independent reference-value rebuild or replay proofs, embargo schedules, and composite system manifests on append-only Transparency Services issuing COSE Receipts {{RFC9942}}.

This RATS specification has **no normative dependency** on any specific transparency-log implementation. Where an Endorser links to supply-chain log proofs or external Merkle anchors, it MAY reference SCITT COSE Receipts {{RFC9942}}, external URIs, or CMW-encapsulated artifacts opaquely.

# Conventions and RATS Role Responsibilities

{::boilerplate bcp14-tagged}

## Mapping to Canonical RATS Roles

This specification uses terminology from the RATS Architecture {{RFC9334}} without introducing parallel non-RATS architectural roles:

Attester:
: The target execution environment (comprising hardware TEEs, accelerators, firmware, bootloaders, and workload binaries) generating Evidence. For runtime attestation of multi-layer confidential computing stacks, Evidence MUST encompass both static root/boot measurements and **runtime event logs** (e.g., TCG Canonical Event Logs, Linux IMA logs, or DICE layer chains) covering dynamically loaded TCB components and configuration manifests. For autonomous or agentic workloads whose mitigations depend on runtime behavior (e.g., what a deployed AI agent decided, believed, or claimed), Evidence or linked runtime artifacts MAY additionally expose cryptographic roots committing to tamper-evident **runtime record chains** (such as {{RFC6962}} Merkle roots or SCITT log roots).

Endorser:
: An entity issuing signed Endorsements consumed by a Verifier. In TMIF, Endorsers fall into two operational categories:
  * *Primary Endorser (System/Component Builder or Operator)*: The entity developing or operating a component (or standalone agent runtime) that declares its threat mitigations, physical TEE scope boundaries, and transparency claim vector.
  * *Independent Evaluator Endorser (Third-Party Auditor)*: An independent laboratory, certification body, or researcher that inspects source code, build pipelines, runtime record replay bundles, formal proofs, or proprietary implementations and issues a signed CoRIM or TMIF Endorsement corroborating (or constraining) the Primary Endorser's claims.

Reference Value Provider (RVP):
: An entity supplying expected cryptographic digests (`Reference Values`) for TCB components-including hardware/VM firmware, OS/sandbox layers, application binaries, or expected runtime record-chain root commitments-against which runtime Evidence and event logs are compared.

Verifier:
: The RATS entity (or a distributed committee of independent Verifiers; see Section 6.1.2) that ingests runtime Evidence (including event logs) from the Attester alongside Reference Values and TMIF Endorsements, validates cryptographic signatures, freshness, and anti-rollback constraints, applies an **Appraisal Policy for Evidence**, and emits signed **Attestation Results** (profiled via EAR {{I-D.ietf-rats-ear}} and AR4SI {{I-D.ietf-rats-ar4si}}).

Relying Party (RP):
: The entity (such as a client device OS egress manager, browser, or enterprise gateway) that evaluates Attestation Results against its **Appraisal Policy for Attestation Results** before transmitting sensitive user data or granting resource access.

Trusted Computing Base (TCB):
: Per {{NIST-TCB}}, the totality of hardware, firmware, hypervisor, and software protection mechanisms within a system whose combination is responsible for enforcing security and privacy invariants. Non-TCB components confined behind verified TCB isolation boundaries need not share the same transparency properties as the TCB itself.

## Entity Trust Relationships and the RVP Provenance Problem

~~~~
  +-----------------------+     +-------------------------------+
  | Primary Endorser &    |     | Independent Evaluator /       |
  | Ref. Value Provider   |     | Rebuild & Replay Verifier     |
  +-----------+-----------+     +---------------+---------------+
              |                                 |
      (CoRIM / TMIF Endorsements        (Corroborating CoRIM /
       + Reference Values)               Audited Endorsements)
              |                                 |
              +----------------+----------------+
                               |
                               v
  +---------------+     +------+-------+     +------------------+
  |   Attester    |---->|   Verifier   |---->|  Relying Party   |
  | (TEE Quotes + |     | (Single or   |     | (Enforces Data   |
  |  Event Logs)  |     |  Committee)  |     |  Egress Policy)  |
  +---------------+     +--------------+     +------------------+
~~~~
{: #fig-rats-flow title="TMIF Data Flow Across RATS Entities"}

A critical set of trust dependencies arises in RATS deployments-particularly across cloud-assisted AI pipelines and Passport or Background-Check topologies {{RFC9334}}:

1. **Opaque RVP Trust**: Where the **Relying Party and Verifier are co-located** on a client device or operated independently of the cloud service provider, if the Verifier does not independently compute Reference Values from source code, it must obtain Reference Values from an RVP (frequently the service provider itself). If the RVP supplies Reference Values without verifiable build provenance, a compromised or coerced RVP can endorse a subverted binary digest, rendering runtime TEE attestation insufficient on its own.
2. **Independent Reproduction of Reference Values and Runtime Records**: TMIF explicitly captures whether commitments are *merely asserted by an RVP* (`rvp_asserted`), *emitted by a hardware-attested isolated builder or runtime* (`attested_builder`), *independently reproducible from public source* (`reproducible_build`), or *mechanically re-derivable via byte-identical third-party replay* of a published runtime record chain (`deterministic_replay`), enabling Verifiers to require mechanical corroboration before appraising a component as falsifiable.
3. **Foundational TCB Opacity**: If a guest workload claims high source transparency and reproducible Reference Values, but the underlying TEE microcode, VM firmware (e.g., virtual BIOS / SVSM), or boot event log is opaque or unendorsed, the guest workload's isolation rests on an unverified TCB base. Section 5.2 defines mandatory Verifier appraisal rules so this opacity is never masked from the Relying Party.
4. **Single-Verifier Centralization Risk**: In deployments where the Verifier operates as a remote service (rather than locally on the Relying Party), trusting a single Verifier introduces a centralized appraisal failure point. Section 6.1.2 explains how TMIF Attestation Results support multi-party **Distributed Verifier Committees** (`k-of-n` quorums) via threshold-signed EAR or `COSE_Sign` multi-signatures without requiring bespoke RATS cryptographic primitives.

# Multi-Dimensional Transparency Vector and Derived Profile Tiers

Earlier revisions of TMIF represented transparency using a single linear integer (`1..5`). Implementation reviews across confidential cloud providers, mobile OEMs, silicon vendors, independent open-source implementers, and formal verification researchers demonstrated that a single scalar conflates orthogonal properties-such as append-only log witnessing, public binary vs. digest-only visibility, open-source vs. third-party NDA audit inspection, security-patch embargo windows, build or record-replay reproducibility, and assurance evaluation rigor (such as Common Criteria {{ISO15408}}).

TMIF therefore defines a normative **5-Dimension Transparency Vector** as its primary data structure, accompanied by optional deterministic mappings to **Build-Layer Derived Profile Tiers** (`L0` through `L5`) and an orthogonal **Record-Layer Replay Tier** for compact policy expression.

## Normative Transparency Vector Dimensions

Each component or threat-mitigation endorsement carries a `transparency-vector` comprising five orthogonal dimensions:

1. **`log_assurance` (Append-Only Ledger & Witnessing)**:
   * `none` (0): Component digests, record roots, and endorsements are not recorded in a public append-only log.
   * `unwitnessed_log` (1): Component digests or record roots are published in an append-only transparency log signed solely by the log operator, without independent third-party witness co-signing (providing tamper-evidence against retroactive history modification, though subject to single-operator split-view risk).
   * `witnessed_log` (2): Component digests, record roots, and endorsements are anchored in an append-only transparency log co-signed by an independent quorum of third-party witnesses (e.g., via SCITT COSE Receipts {{RFC9942}}) or committed to a public, independently verifiable external timestamp anchor.

2. **`artifact_visibility` (Who Can Inspect the Artifact)**:
   * `none` (0): Neither binary digests nor artifacts are disclosed outside the operator.
   * `digest_only` (1): **Only the cryptographic digest** (measurement or root hash) is publicly disclosed; the executable binary, source code, or underlying runtime records remain proprietary.
   * `auditor_restricted` (2): Executable binaries, source code, and/or runtime record chains are disclosed to accredited independent third-party Evaluators (e.g., under confidentiality agreements), without general public distribution.
   * `public_binary` (3): The exact executable binary (or published runtime record bundle and leaf hashes) matching the attested measurement or root commitment is publicly downloadable for dynamic black-box analysis, fuzzing, or replay verification.
   * `public_source` (4): Complete human-readable source code corresponding to the component version (and, where applicable, the complete record-chain schema and verification tooling) is publicly accessible.

3. **`disclosure_timing` (When Inspection Is Possible)**:
   * `never` (0): Artifact is not disclosed for external inspection.
   * `audit_time_only` (1): Inspected at a discrete point-in-time evaluation prior to or after release, without continuous public availability.
   * `embargoed_retrospective` (2): Source code, binary artifacts, or runtime record bundles are released publicly after a bounded embargo window (`max_embargo_seconds`), accommodating coordinated vulnerability patches, privacy redaction windows, or commercial release windows while guaranteeing retrospective falsifiability.
   * `pre_deployment` (3): Source code, build provenance, or binary/record artifacts are publicly inspectable at or prior to production deployment (or continuously published alongside anchored runtime checkpoints before a Relying Party is asked to rely on them).

4. **`refval_reproducibility` (Reference Value and Record-Chain Reproducibility)**:
   * `rvp_asserted` (0): Reference Values or runtime commitments are asserted by the RVP/Endorser without independent re-derivation.
   * `attested_builder` (1): Reference Values are generated inside a hardware-attested, hermetically isolated build environment binding a source tree digest to the output binary digest (or runtime commitments are sealed by a hardware-attested runtime logger).
   * `reproducible_build` (2): Deterministic build pipeline (`public_source` + hermetic build recipe) enabling any independent party to recompile the source and cryptographically reproduce the exact byte-identical Reference Value digest.
   * `deterministic_replay` (3): Published tamper-evident runtime record bundle (e.g., chained decision, belief, or event records, manifest, leaf hashes, and inclusion/anchor proofs) enabling any independent party to mechanically re-derive the byte-identical cryptographic root (e.g., {{RFC6962}} Merkle root) and check it against the anchored commitment without trusting the Endorser.

5. **`verification_rigor` (Assurance & Formal Proof Depth)**:
   * `unverified` (0): Self-asserted by Primary Endorser without independent testing or formal proof.
   * `dynamic_testing` (1): Subjected to automated fuzzing, black-box dynamic analysis, or conformance suites.
   * `independent_audit` (2): Manually and/or tool-audited by an independent Evaluator Endorser (optionally qualified by an `assurance_profile` URI such as Common Criteria EAL {{ISO15408}}).
   * `formal_spec_proof` (3): Machine-checked mathematical proof of the **protocol specification or architectural design model** (e.g., TLA+, ProVerif, Tamarin). Crucially, `formal_spec_proof` remains valid across routine implementation patches that preserve protocol invariants, avoiding deployment deadlocks during urgent firmware or security updates.
   * `formal_impl_proof` (4): Machine-checked mathematical proof of **executable implementation or binary invariants** (e.g., Coq, Lean, Isabelle/HOL) bound to the exact attested build.

### Privacy-Redacted Runtime Record Bundles

Runtime record-chain Claimants subject to data-protection or privacy regulations may publish a record bundle in which sensitive rows or fields are redacted, while each redacted row retains the cryptographic leaf hash of its original unredacted record so that any third party can still mechanically re-derive the exact anchored Merkle root. Such hash-preserving redacted bundles satisfy `deterministic_replay` (`refval_reproducibility == 3`) and `artifact_visibility == public_binary` (3) with respect to chain integrity and root re-derivation. However, because redacted rows are not inspectable in cleartext, Endorsers publishing hash-preserving redacted bundles MUST set `record_bundle_redacted = true` in `transparency-vector-map` (and Verifiers MUST propagate `record_bundle_redacted = true` into `ear-tmif-appraisal-map`) so Evaluators and Relying Parties can distinguish full public record bundles from hash-preserving redacted bundles.

## Optional Derived Profile Tiers and Record-Replay Tiers

For backward compatibility with policy frameworks that express coarse monotonicity thresholds, a Verifier MAY compute a **Build-Layer Derived Profile Tier** (`derived-tier`, `0..6`) from a component's `transparency-vector` only when *all* minimum vector predicates in {{tab-derived-tiers}} are satisfied. Every tier in {{tab-derived-tiers}} strictly implies all lower tiers (`L5 => L4 => L3 => L2 => L1b => L1a`).

| Tier | Code | Minimum Vector Predicates Required |
| :--- | :--- | :--- |
| **L0** | `0` | Default when `L1a` predicates are not met (opaque / unlogged). |
| **L1a** | `1` | `log_assurance >= unwitnessed_log` AND `artifact_visibility >= digest_only` *(Operator-logged digest without 3P witnesses)*. |
| **L1b** | `2` | `log_assurance == witnessed_log` AND `artifact_visibility >= digest_only` *(Witness-quorum or externally anchored digest; binary/records may remain proprietary)*. |
| **L2** | `3` | `L1b` + (`artifact_visibility >= public_binary` OR (`artifact_visibility == auditor_restricted` AND `verification_rigor >= independent_audit`)). |
| **L3** | `4` | `L1b` + `artifact_visibility == public_source` + `disclosure_timing >= embargoed_retrospective`. |
| **L4** | `5` | `L3` + `disclosure_timing == pre_deployment` + `refval_reproducibility == reproducible_build` *(Software build reproducibly compiled from public source)*. |
| **L5** | `6` | `L4` + `verification_rigor == formal_impl_proof` *(North Star tier for critical microkernels/guards)*. |
{: #tab-derived-tiers title="Strictly Monotonic Build-Layer Derived Profile Tiers"}

To preserve strict build-layer monotonicity while enabling Relying Parties to unambiguously distinguish reproducible software builds from mechanically replayable runtime record chains, **Record-Layer Replay Verification** is computed orthogonally via `record-replay-tier` (`0..3`) in {{tab-record-replay-tiers}}:

| Replay Tier | Code | Minimum Vector Predicates Required |
| :--- | :--- | :--- |
| **None** | `0` | Default when runtime record replay predicates are not met. |
| **Anchored Root** | `1` | `log_assurance >= unwitnessed_log` AND `artifact_visibility >= digest_only` for a runtime record-chain component whose root commitment is logged without full public replay. |
| **Deterministic Replay** | `2` | `log_assurance == witnessed_log` AND `artifact_visibility >= public_binary` AND `disclosure_timing >= embargoed_retrospective` AND `refval_reproducibility == deterministic_replay` *(Record-layer equivalent of mechanical `L4` falsifiability)*. |
| **Formally Verified Replay** | `3` | `record_replay_tier == 2` AND `verification_rigor == formal_impl_proof` *(Deterministic replay paired with a machine-checked implementation invariant proof)*. |
{: #tab-record-replay-tiers title="Orthogonal Record-Layer Replay Verification Tiers"}

*Note on Disambiguating Build-Layer and Record-Layer Verification*: Earlier drafts assigned code `5` in {{tab-derived-tiers}} to both Build-Layer `L4` and Record-Layer `L4`, which broke strict build-layer monotonicity (allowing a `public_binary`, `embargoed_retrospective` record chain to satisfy `L4`/`L5` without satisfying `L3` or `pre_deployment`) and prevented EAR Relying Parties from distinguishing build reproducibility from record replay via tier codes alone. Exhaustive enumeration over the 1,200-point vector space confirms that Build-Layer `L4` (4 vector points) and Record-Layer deterministic replay (16 vector points) are strictly disjoint. Separating `record-replay-tier` from `derived-tier` restores strict monotonicity on {{tab-derived-tiers}} while giving record-layer Claimants (such as deployed AI agents publishing chained, externally anchored decision logs) an unambiguous signal (`record-replay-tier >= 2`) of mechanical falsifiability.

## Asserted vs. Mechanically Demonstrable Claims

A valid cryptographic signature from a Primary Endorser proves authenticity of the declaration, **not** truth of the underlying transparency claim. Implementations SHOULD strictly distinguish between two evidentiary classes without requiring separate wrapper schemas:

1. **Self-Asserted Claims**: Claims whose truth cannot be checked purely by deterministic computation over published artifacts-for example, `governance-claims`, `auditor_restricted` NDA reviews, or unverified `transparency-vector` values declared solely by a Primary Endorser. Such claims rely on Independent Evaluator Endorser corroboration or institutional trust.
2. **Mechanically Demonstrable Claims**: Claims that survive or fail refutation mechanically when any third party executes a deterministic check over published artifacts. Each vector dimension maps to a distinct verification check:
   * `log_assurance`: Verifying a `COSE Receipt` {{RFC9942}} (with an independent witness quorum when `witnessed_log`) or a confirmed public append-only external anchor proof committing to the log checkpoint.
   * `artifact_visibility`: Retrieving and verifying the published binary, source tree, or record bundle (and noting `record_bundle_redacted` where hash-preserving redaction is used).
   * `disclosure_timing`: Checking that publication occurred at or before deployment (`pre_deployment`) or that a post-embargo opening matches `precommitted-source-digest`.
   * `refval_reproducibility`: Reproducing a byte-identical binary digest via `reproducible_build` or re-deriving a byte-identical Merkle root via `deterministic_replay`.
   * `verification_rigor` (levels `3` and `4`): Executing a machine proof checker over the linked `formal_spec_proof` or `formal_impl_proof` artifact bound to the target specification or build.

Verifiers and Evaluators **MUST NOT** treat a Primary Endorser's self-asserted `transparency-vector`, `derived-tier`, or `record-replay-tier` as verified solely on the basis of signature validation. Because a Verifier may mechanically verify one dimension (such as `deterministic_replay`) while leaving other dimensions (such as `log_assurance` or `verification_rigor == formal_impl_proof`) unchecked, scalar `ear-tmif-appraisal-map.verification_basis` MUST represent the **weakest evidentiary basis** (`not_appraised < self_asserted < auditor_corroborated < mechanically_verified`) across every vector dimension relied upon by the conveyed `effective_guardrail_tier`, `record_replay_tier`, or Relying Party policy floor (and MUST be set to `not_appraised` when appraisal fails). Verifiers SHOULD additionally populate `verification_basis_by_dimension` so Relying Parties can inspect exactly which dimensions were mechanically verified and which remain self-asserted.

## Separation of Transparency from Common Criteria Assurance Levels

Transparency (falsifiability by external parties) and Evaluation Assurance (rigor of design/testing review, such as Common Criteria `EAL1` through `EAL7` {{ISO15408}}) are distinct axes that MUST NOT be conflated:

* A proprietary hardware security module or TEE microcode certified at Common Criteria `EAL6+` has high `verification_rigor` (`independent_audit` with `assurance_profile = "urn:iso:std:iso-iec:15408:eal6"`), yet its `artifact_visibility` may remain `auditor_restricted` or `digest_only` rather than `public_source`.
* Conversely, an open-source, reproducibly built sandbox (`artifact_visibility = public_source`, `refval_reproducibility = reproducible_build`) offers maximal public falsifiability even if it has not undergone a formal Common Criteria Protection Profile evaluation.

Carrying `assurance_profile` alongside `verification_rigor` allows Verifiers to reuse established certification semantics (Common Criteria, GlobalPlatform, FIPS 140-3) without distorting public transparency claims.

# Normative Data Formats and RATS Bindings

To integrate seamlessly into existing RATS pipelines while supporting greenfield deployments, TMIF defines three normative CDDL {{RFC8610}} representations:

1. **CoRIM Extension (`draft-ietf-rats-corim`)**: Carries TMIF claims inside CoMID `endorsed-triple-record` and `conditional-endorsement-triple-record` structures.
2. **EAR Appraisal Extension (`draft-ietf-rats-ear`)**: Carries Verifier-appraised transparency vectors, build/record tiers, and TCB opacity indicators in Attestation Results (both `ear+cwt` CBOR and `ear+jwt` JSON).
3. **Standalone CMW-Compatible TMIF Endorsement (`RFC 9999`)**: Self-contained CBOR (`application/tmif+cbor`) or JSON (`application/tmif+json`) Endorsement structure for composite system hierarchies and independent open-source Claimants/Endorsers.

## Dual JSON and CBOR Serialization Rules

Maps shared across CBOR {{RFC8949}} and JSON {{RFC8259}} encodings use the dual-format generic rule `JC<J, C> = JSON-ONLY<J> / CBOR-ONLY<C>` (matching the pattern in {{I-D.ietf-rats-ear}}). Encoders and parsers MUST enforce strict format separation:

* In **CBOR** encodings (`CoRIM`, `application/tmif+cbor`, `ear+cwt`), every `JC<J, C>` map key MUST be encoded as the integer label `C` (`CBOR-ONLY<C>`), and binary digests MUST be encoded as raw byte strings (`bstr`). Mixing text and integer keys inside the same CBOR map is forbidden; parsers MUST reject CBOR maps that use `J` text keys where `C` integer keys are defined.
* In **JSON** encodings (`application/tmif+json`, `ear+jwt`), every `JC<J, C>` map key MUST be encoded as the `snake_case` text string `J` (`JSON-ONLY<J>`), and binary values (`digest-entry.val`, `nonce`, `receipt`, or `provenance_statement_cti`) MUST be encoded as unpadded base64url strings per Section 5 of {{RFC4648}}.

## CoRIM Endorsement and Conditional Endorsement Binding

### Relationship to Native CoRIM Layers

Concise Reference Integrity Manifests (CoRIM) {{I-D.ietf-rats-corim}} already provide native structures (`reference-triple-record`, `endorsed-triple-record`, `environment-map`, and `measurement-values-map`) for conveying hardware, firmware, bootloader, and OS/application reference digests, **application/binary signing keys and signer identities**, and security version numbers (SVNs). TMIF does **not** duplicate CoRIM's measurement, application-signature, or environment identification layers; Verifiers evaluating binary or package code signatures SHOULD bind those signer identities directly via native CoRIM cryptographic key measurements. Instead, TMIF extends CoRIM's endorsed claims to express *falsifiability metadata* not covered by base CoRIM: artifact visibility, disclosure/embargo timing, reference-value build or record-replay reproducibility, witnessed log anchors, physical TEE threat boundaries, and governance controls.

### CoRIM CDDL Extension

When carried inside a CoMID (`concise-mid-tag`), TMIF extends `$$measurement-values-map-extension` so transparency claims can be asserted directly in an `endorsed-triple-record` or conditionally activated via a `conditional-endorsement-triple-record` only when live runtime Evidence (including TEE quotes and runtime event logs) matches specified `stateful-environment-record` conditions:

~~~~ cddl
; Dual-format JSON/CBOR key helpers (cf. draft-ietf-rats-ear)
JC<J, C> = JSON-ONLY<J> / CBOR-ONLY<C>
JSON-ONLY<T> = T   ; Active only in JSON serializations
CBOR-ONLY<T> = T   ; Active only in CBOR serializations

; Extension to draft-ietf-rats-corim measurement-values-map
$$measurement-values-map-extension //= (
  ? &(tmif-claims: -70001) => tmif-component-claims
)

tmif-component-claims = {
  &(component-role: 1) => component-role-type,
  &(vector: 2) => transparency-vector-map,
  ? &(derived-tier: 3) => 0..6,
  ? &(mitigated-threats: 4) => [ + mitigation-claim-map ],
  ? &(governance-claims: 5) => [ + governance-claim-map ],
  ? &(supply-chain-receipts: 6) => [ + supply-chain-anchor ],
  ? &(record-replay-tier: 7) => 0..3,
  * $$tmif-component-extension
}

; Canonical roles: integer in CBOR, snake_case string in JSON
component-role-type =
  CBOR-ONLY<component-role-int / int .le -65536> /
  JSON-ONLY<component-role-str / uri-or-urn>

component-role-int = &(
  foundational-tcb: 1,        ; Silicon RoT, TEE ucode, VM FW
  isolation-guardrail: 2,     ; Sandbox, egress proxy, key broker
  application-logic: 3,       ; Confidential service / agent
  opaque-data-payload: 4,     ; Confined weights / datasets
  untrusted-host: 5,          ; Outside TCB isolation boundary
  federated-remote-service: 6 ; Independently attested 3P TEE
)

component-role-str =
  "foundational_tcb" / "isolation_guardrail" /
  "application_logic" / "opaque_data_payload" /
  "untrusted_host" / "federated_remote_service"

transparency-vector-map = {
  ; 0=none, 1=unwitnessed, 2=witnessed
  JC<"log_assurance", 1> => 0..2,
  ; 0=none, 1=digest, 2=auditor, 3=bin, 4=src
  JC<"artifact_visibility", 2> => 0..4,
  ; 0=never, 1=audit, 2=embargoed, 3=pre-deploy
  JC<"disclosure_timing", 3> => 0..3,
  ; Required when disclosure_timing == 2
  ? JC<"max_embargo_seconds", 4> => uint,
  ; 0=rvp, 1=attested, 2=repro-build, 3=replay
  JC<"refval_reproducibility", 5> => 0..3,
  ; 0=unverified .. 4=formal-impl
  JC<"verification_rigor", 6> => 0..4,
  ; e.g., ISO 15408 EAL / Protection Profile URNs
  ? JC<"assurance_profiles", 7> => [ + uri-or-urn ],
  ; True when public record bundle uses hash-preserving redaction
  ? JC<"record_bundle_redacted", 8> => bool
}

mitigation-claim-map = {
  JC<"threat_id", 1> => uri-or-urn,
  ? JC<"threat_category", 2> => "stride" / "physical" /
                                "policy_governance" /
                                "runtime_behavior" / tstr,
  ; Explicit false when physical attacks are out of scope
  JC<"in_scope", 3> => bool,
  ? JC<"description", 4> => tstr,
  ? JC<"vector_override", 5> => transparency-vector-map,
  ; Build artifacts OR runtime record replay bundles
  ? JC<"artifacts", 6> => [ + uri-or-urn ],
  * $$tmif-mitigation-extension
}

governance-claim-map = {
  JC<"policy_id", 1> => uri-or-urn,
  ? JC<"jurisdiction", 2> => tstr,
  JC<"enforcement_mechanisms", 3> => [ + tstr ],
  ? JC<"artifacts", 4> => [ + uri-or-urn ]
}

supply-chain-anchor =
  uri-or-urn /                ; Log entry, repo, replay, or proof
  CBOR-ONLY<bstr .cbor any> / ; Embedded COSE Receipt / CMW
  scitt-receipt-ref           ; Bound SCITT statement + receipt

scitt-receipt-ref = {
  ; Target statement CWT cti (bstr in CBOR, b64url in JSON)
  JC<"provenance_statement_cti", 1> =>
    CBOR-ONLY<bstr> / JSON-ONLY<tstr>,
  ; COSE Receipt (RFC 9942) bytes (bstr in CBOR, b64url in JSON)
  JC<"receipt", 2> => CBOR-ONLY<bstr> / JSON-ONLY<tstr>,
  ? JC<"statement_digest", 3> => digest-entry
}

uri-or-urn = tstr
~~~~
{: #fig-corim-cddl title="CDDL for CoRIM TMIF Extension"}

Using CoRIM's `conditional-endorsement-triple-record`, an Independent Evaluator Endorser or Verifier-trusted RVP can express rules of the form: *"IF the Attester's environment-map and runtime event logs match CPU TEE firmware SVN >= X AND sandbox binary digest == H_sandbox, THEN endorse `isolation-guardrail` with `transparency-vector = {log: 2, visibility: 4, timing: 3, repro: 2, rigor: 3}`."*

Where an Endorser binds a SCITT COSE Receipt {{RFC9942}} to a component claim, Endorsers SHOULD use `scitt-receipt-ref` (populating `provenance_statement_cti` and optionally `statement_digest`) rather than an opaque `bstr .cbor any` so Verifiers can cross-check that the receipt matches the declared SCITT Provenance Statement.

### Build-Time vs. Runtime Behavioral Artifacts

When `mitigation-claim-map` addresses threats regarding how a model or service binary was constructed, `artifacts` URIs typically point to source repositories, build recipes, SLSA provenance, or audit reports. By contrast, threats regarding **what a deployed AI agent or dynamic service did at runtime** (e.g., recording decisions, beliefs, policy checks, or external actions) have no build-time artifact unless the runtime emits tamper-evident records. For `threat_category == "runtime_behavior"` claims, Endorsers SHOULD populate `artifacts` with URIs pointing to tamper-evident runtime record bundles (such as chained decision/event logs, leaf hashes, manifests, and external Merkle anchor proofs) so Evaluators can test claims via `deterministic_replay`.

## Standalone TMIF Endorsement Representation (CMW / JSON / CBOR)

For heterogeneous distributed topologies (e.g., a CPU TEE coordinating over an attested channel with a GPU/TPU accelerator TEE or invoking a federated third-party model) or independent open-source Claimants/Endorsers publishing signed metadata wrapped in a RATS Conceptual Message Wrapper (CMW) {{RFC9999}}, `COSE_Sign1` {{RFC9052}}, or `JWS` {{RFC7515}}, the standalone `tmif-endorsement` structure is defined as follows:

~~~~ cddl
tmif-endorsement = {
  JC<"tmif_version", 1> => "0.3.0",
  JC<"system_identifier", 2> => uri-or-urn,
  JC<"system_version", 3> => tstr,
  JC<"issued_at", 4> => tmif-timestamp,
  JC<"valid_until", 5> => tmif-timestamp,
  ? JC<"nonce", 6> => CBOR-ONLY<bstr> / JSON-ONLY<tstr>,
  ; Required when >1 TCB node or nested submodules exist
  ? JC<"total_tcb_node_count", 7> => uint,
  JC<"components", 8> => [ + tmif-component-node ],
  ? JC<"governance_claims", 9> => [ + governance-claim-map ],
  ? JC<"endorsement_id", 10> => uri-or-urn / CBOR-ONLY<bstr>,
  ? JC<"supersedes", 11> => [ + digest-entry ],
  ? JC<"sequence_number", 12> => uint,
  ? JC<"inter_component_channels", 13> =>
    [ + rats-channel-binding-claim ],
  * $$tmif-endorsement-extension
}

tmif-component-node = {
  JC<"component_identifier", 1> => uri-or-urn,
  JC<"component_version", 2> => tstr,
  JC<"component_role", 3> => component-role-type,
  ? JC<"reference_measurements", 4> => [ + digest-entry ],
  JC<"transparency_vector", 5> => transparency-vector-map,
  ? JC<"derived_tier", 6> => 0..6,
  ? JC<"claims", 7> => [ + mitigation-claim-map ],
  ? JC<"supply_chain_receipts", 8> => [ + supply-chain-anchor ],
  ? JC<"submodules", 9> => [ + tmif-component-node ],
  ; For federated-remote-service nodes
  ? JC<"remote_endorsement_uri", 10> => uri-or-urn,
  ? JC<"record_replay_tier", 11> => 0..3,
  * $$tmif-node-extension
}

rats-channel-binding-claim = {
  JC<"source_component_id", 1> => uri-or-urn,
  JC<"target_component_id", 2> => uri-or-urn,
  JC<"protocol", 3> => "ra_tls_1_3" / "noise_attested" /
                       "pcie_tdisp" / tstr,
  ? JC<"attested_mutual", 4> => bool,
  ; Measured policy for external I/O proxy
  ? JC<"egress_policy_digest", 5> => digest-entry
}

digest-entry = {
  ; IANA COSE Hash Algorithm ID (RFC 9054), e.g., -16 (SHA-256)
  JC<"alg", 1> => int,
  ; Raw bytes in CBOR (bstr); unpadded base64url in JSON (tstr)
  JC<"val", 2> => CBOR-ONLY<bstr> / JSON-ONLY<tstr>,
  ? JC<"measurement_source", 3> => "tee_quote" / "event_log" /
                                   "config_manifest" /
                                   "runtime_record_root" / tstr
}

; UTC epoch seconds in CBOR; UTC RFC 3339 string in JSON
tmif-timestamp = CBOR-ONLY<uint> / JSON-ONLY<time-rfc3339>

time-rfc3339 = tstr .regexp
  "[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z"
~~~~
{: #fig-standalone-cddl title="CDDL for Standalone Composite TMIF Endorsement"}

### Normative Freshness, Wire-Type, and Chaining Field Definitions

To prevent ambiguity and cross-draft wire-type drift across static, interactive, CBOR, and JSON implementations, the following fields in `tmif-endorsement` have strict semantics:

* **`issued_at` (REQUIRED)**: Timestamp indicating when the Endorsement was generated and signed (`uint` UTC seconds since 1970-01-01T00:00:00Z in CBOR, harmonizing with CWT `iat` and {{I-D.laurie-scitt-tmif-profile}}; {{RFC3339}} UTC string with `Z` suffix in JSON). It MUST NOT be omitted; a Verifier MUST reject any standalone `tmif-endorsement` lacking `issued_at`. (When TMIF claims are carried inside CoRIM {{I-D.ietf-rats-corim}}, the enclosing `corim-validity-map` MUST likewise populate both `not-before` and `not-after`.)
* **`valid_until` (REQUIRED)**: Timestamp (`tmif-timestamp`) indicating the latest time at which the Endorsement may be accepted. `valid_until` MUST be strictly later than `issued_at`.
* **`digest-entry` (`alg` and `val`)**: `alg` MUST be an integer identifier registered in the IANA "COSE Algorithms" registry for hash functions {{RFC9054}} (for example, `-16` for SHA-256, `-43` for SHA-384, `-44` for SHA-512), harmonizing with `hash-entry` in {{I-D.laurie-scitt-tmif-profile}} and eliminating identifier collisions with the Named Information Hash Algorithm Registry. `val` MUST contain raw digest bytes (`bstr`) in CBOR and unpadded base64url ({{RFC4648}} Section 5) in JSON so `supersedes` and reference-value digest comparisons are byte-deterministic across encodings.
* **`nonce` (OPTIONAL)**: Cryptographic freshness challenge (minimum 64 bits of entropy; 128 bits RECOMMENDED; raw `bstr` in CBOR, unpadded base64url `tstr` in JSON). `nonce` SHOULD be omitted in statically published, cacheable Endorsements (where freshness is governed by `issued_at`, `valid_until`, and supersession/log checks), and MUST be echoed verbatim when generated in response to an interactive Verifier challenge.
* **`endorsement_id` (OPTIONAL)**: Unique identifier for this Endorsement instance (e.g., a URN or UUID) used for cross-referencing by audit endorsements or revocation signals.
* **`supersedes` (OPTIONAL)**: One or more cryptographic digests (`digest-entry`) of the serialized signed Endorsement document(s) immediately superseded by this Endorsement, forming a hash-linked declaration chain analogous to predecessor linkage in tamper-evident record logs.
* **`sequence_number` (OPTIONAL)**: Strictly monotonically increasing unsigned integer per `system_identifier` and Endorser key, enabling Verifiers to detect replay of older, unexpired Endorsements.

## EAR Attestation Results Appraisal Extension

After appraising runtime Evidence and event logs against Reference Values and TMIF Endorsements, the RATS Verifier conveys the appraised transparency posture to the Relying Party inside an EAT Attestation Result (EAR) {{I-D.ietf-rats-ear}} alongside the AR4SI Trustworthiness Vector {{I-D.ietf-rats-ar4si}}. Following {{I-D.ietf-rats-ear}} Section 4.5, the extension key uses `JC<"ear_tmif_appraisal", -70002>` so both `ear+cwt` (CBOR) and `ear+jwt` (JSON) serializations are fully defined:

~~~~ cddl
; Extension to draft-ietf-rats-ear submod appraisal map (Sec 4.5)
$$ear-appraisal-extension //= (
  ? JC<"ear_tmif_appraisal", -70002> => ear-tmif-appraisal-map
)

ear-tmif-appraisal-map = {
  JC<"foundational_tcb_transparent", 1> => bool,
  JC<"all_tcb_nodes_attested", 2> => bool,
  JC<"effective_guardrail_vector", 3> => transparency-vector-map,
  ? JC<"effective_guardrail_tier", 4> => 0..6,
  ? JC<"minimum_tcb_tier", 5> => 0..6,
  ? JC<"physical_attacks_in_scope", 6> => bool,
  ? JC<"unattested_or_opaque_components", 7> => [ + uri-or-urn ],
  ; Weakest basis across dimensions read by tier/policy floor
  ? JC<"verification_basis", 8> => verification-basis-value,
  ? JC<"record_replay_tier", 9> => 0..3,
  ? JC<"record_bundle_redacted", 10> => bool,
  ; Optional per-dimension evidentiary basis breakdown
  ? JC<"verification_basis_by_dimension", 11> => vector-basis-map
}

verification-basis-value =
  "not_appraised" / "self_asserted" /
  "auditor_corroborated" / "mechanically_verified" / tstr

vector-basis-map = {
  ? JC<"log_assurance", 1> => verification-basis-value,
  ? JC<"artifact_visibility", 2> => verification-basis-value,
  ? JC<"disclosure_timing", 3> => verification-basis-value,
  ? JC<"refval_reproducibility", 5> => verification-basis-value,
  ? JC<"verification_rigor", 6> => verification-basis-value
}

; Standalone RFC 8610 extension-socket defaults
$$tmif-component-extension //= ()
$$tmif-mitigation-extension //= ()
$$tmif-endorsement-extension //= ()
$$tmif-node-extension //= ()
~~~~
{: #fig-ear-cddl title="CDDL for EAR Transparency Appraisal Claims"}

# Verifier Appraisal Policy Considerations

## Heterogeneous Systems, Multi-Node Topology, and the Combinatorics Problem

Production cloud and edge systems-such as confidential AI inference clusters-comprise dozens of hardware, firmware, sandbox, egress-proxy, and model components with inherently heterogeneous transparency profiles. Requiring every component in a system to achieve `L5` (`formal_impl_proof` + `public_source`) creates an intractable combinatorics problem and is incompatible with proprietary silicon microcode or commercial machine-learning weights.

Rather than mandating a single naive global minimum across non-critical components, Verifier Appraisal Policies SHOULD evaluate transparency vectors **by `component-role`** while strictly enforcing topology completeness and channel security:

1. **Isolation Guardrail Dominance (`isolation-guardrail`)**: If an application binary or model weight (`opaque-data-payload`, e.g., `digest_only` + `witnessed_log` / `L1b`) is strictly confined inside a zero-egress sandbox or L7 proxy (`isolation-guardrail`) whose runtime measurement is attested and whose transparency vector satisfies `public_source` + `reproducible_build` (`L4`), the Verifier MAY appraise data-exfiltration mitigations at the guardrail's `L4` level, provided the sandbox boundary itself is verified by runtime Evidence.
2. **Controlled External I/O Enforcement**: Where a confidential workload must initiate outbound network requests (for example, fetching public internet data for retrieval-augmented generation or invoking external tools), all external I/O MUST traverse an attested `isolation-guardrail` egress proxy whose domain allow-lists, PII redaction / data-minimization rules, or IP-blinding relay bindings are measured in the Attester's runtime event log (`config_manifest` / `egress_policy_digest`) and referenced in `mitigation-claim-map`. Direct, unmediated external network egress from application logic invalidates containment claims.
3. **Multi-Node Completeness (`total_tcb_node_count`), Recursive Submodules, and Unverified-Node Downgrade**: Where plaintext user data traverses multiple nodes or nested `submodules` (e.g., CPU TEE host to GPU/TPU TEE accelerator, or composite subsystems with nested component hierarchies), `total_tcb_node_count` MUST be populated in `tmif-endorsement` and MUST equal the total number of distinct TCB nodes discovered across a complete recursive traversal of `components` and all nested `submodules`, excluding only `untrusted-host` (role `5`, which lies outside the TCB and is likewise excluded from SCITT composite manifests in {{I-D.laurie-scitt-tmif-profile}}). The Verifier MUST recursively walk `components` and all nested `submodules`, verify Evidence and mutually attested `inter_component_channels` (such as RA-TLS 1.3 {{RFC9266}}, mutually attested Noise, or hardware PCIe TDISP/IDE bound to each node's attested ephemeral public key) across *all* `total_tcb_node_count` TCB nodes. If `total_tcb_node_count` is omitted on a multi-node or nested endorsement, disagrees with the recursive TCB node count, or if any TCB node (including any recursive submodule) is omitted, unattested, or reachable over an unattested link, the Verifier MUST set `all_tcb_nodes_attested = false` and list the missing or unverified nodes in `unattested_or_opaque_components`. Crucially, when `all_tcb_nodes_attested == false`, the Verifier **MUST NOT** summarize overall system security as the minimum tier of only the attested subset; effective transparency for any data path traversing an unattested or insecure node drops **below** the lowest evaluated tier to `L0` (unverified).
4. **Federated Third-Party Model and Service Invocation**: When an attested system (System A, e.g., an OEM agent backend) invokes a third-party model hosted remotely by another organization (System B) rather than confining model weights locally as an `opaque-data-payload`, System A MUST act as a chained RATS Relying Party/Verifier over a mutually attested channel (`inter_component_channels`), verifying System B's runtime Evidence against System B's own signed TMIF Endorsement (linked via `remote_endorsement_uri`) or EAR. System B MUST be declared as a `federated-remote-service` node and counted within `total_tcb_node_count`; forwarding plaintext user data from an attested front-end to an unattested third-party model MUST cause `all_tcb_nodes_attested = false` (preventing "TEE laundering").

## Foundational TCB and VM Firmware Opacity Rule

A Relying Party cannot make an informed trust decision if guest workloads claim high transparency while underlying platform firmware is opaque:

* **Canonical Role Enforcement (No String-Alias Shadowing)**: In CBOR encodings, Endorsers MUST represent the six defined roles strictly by their canonical integers (`1..6`) and MUST NOT encode text aliases (such as `"foundational_tcb"`) or arbitrary non-standard identifiers to evade foundational-TCB checks. Private role extensions MUST use negative private-use integers (`<= -65536`) in CBOR or URIs/URNs in JSON, and MUST NOT shadow canonical roles. Verifiers MUST reject any Endorsement that uses a disallowed string alias in CBOR or a non-canonical casing/spelling variant of a defined role in JSON. Furthermore, if any component residing beneath the guest execution boundary (or attested via TEE hardware/firmware/boot measurement sources) declares an unrecognized private role, the Verifier MUST fail closed and appraise it under the `foundational-tcb` opacity rule below.
* **Opacity Propagation**: If any component with `component-role == foundational-tcb` (including TEE microcode loader, virtual machine firmware / SVSM / vBIOS, or early-boot runtime event log root) has `artifact_visibility == none` or lacks verified Reference Values matching the Attester's Evidence/event logs, the Verifier MUST set `foundational_tcb_transparent = false` in `ear-tmif-appraisal-map` and list the opaque layer in `unattested_or_opaque_components`.
* **AR4SI Capping**: Additionally, when `foundational_tcb_transparent == false`, the Verifier SHOULD cap the AR4SI `hardware` or `executables` trustworthiness claim outside the highest Affirming tier (or mark Warning per local policy) so Relying Parties cannot mistake an `L4` guest container on an opaque hypervisor/firmware base for a fully transparent TCB.

## Normative Walkthrough: Client Device Egress Gate

Consider a mobile handset acting as a Relying Party before sending ambient personal context to a remote cloud AI service:

1. The handset initiates a TLS 1.3 {{RFC9846}} session and receives (via RATS Passport or Background-Check topology) an EAR token bound to the TLS channel {{RFC9266}}.
2. The handset's local **Appraisal Policy for Attestation Results** verifies:
   * Standard AR4SI trustworthiness claims (`instance-identity`, `hardware`, `executables`, `configuration`) are Affirming;
   * `ear_tmif_appraisal.all_tcb_nodes_attested == true`;
   * `ear_tmif_appraisal.foundational_tcb_transparent == true` (or explicitly accepted under a known hardware vendor Common Criteria `assurance_profiles` entry);
   * `ear_tmif_appraisal.verification_basis` is `mechanically_verified` or `auditor_corroborated` (not merely `self_asserted`); and
   * `ear_tmif_appraisal.effective_guardrail_vector` (and, where runtime behavioral auditing is required, `ear_tmif_appraisal.record_replay_tier >= 2`) meets the OS policy floor (for example, `log_assurance == witnessed_log`, `refval_reproducibility >= attested_builder`, and egress sandbox `artifact_visibility == public_source`).
3. Only if both runtime attestation and TMIF transparency thresholds pass does the handset transmit user data over the bound session.

# Security Considerations

TMIF documents communicate security, privacy, and governance claims but do not themselves enforce runtime isolation. The integrity, authenticity, confidentiality, and freshness of a TMIF document are paramount; if an attacker can alter, relay, or forge TMIF metadata, relying parties and evaluators could be misled into trusting compromised or subverted components.

## Integrity Protection, Independent Key Binding, and Multi-Party Signatures

Standalone TMIF Endorsements and CoRIM packages MUST be cryptographically signed using `COSE_Sign1` / `COSE_Sign` {{RFC9052}} or JSON Web Signature (`JWS`) {{RFC7515}} (e.g., compact serialization with `EdDSA` over Ed25519). Verifiers MUST validate signatures against configured Endorser trust anchors before parsing claims and MUST fail closed on invalid or untrusted signatures. Signed headers SHOULD include explicit key identifiers-such as `kid`, JWK Thumbprints {{RFC7638}}, or COSE Key Thumbprints {{RFC9679}}-to enable deterministic offline verification.

### Out-of-Band Root-of-Trust Binding for Independent Endorsers

While ecosystem platforms (such as mobile OS vendors or enterprise federations) typically distribute pre-provisioned Endorser trust anchors to Verifiers, independent open-source or third-party Primary Endorsers face a bootstrapping gap: **co-hosting a verifying public key alongside a signed TMIF Endorsement in the same source repository or origin is insufficient to establish an independent Root of Trust**, because an attacker who compromises the repository can replace both the Endorsement and the verifying key simultaneously.

Independent Endorsers SHOULD bind their verifying keys outside their own source repository via one or more of the following mechanisms, depending on Relying Party policy:

1. **Domain-Bound Discovery**: Publishing the public key set at an HTTPS origin under `/.well-known/jwks.json` backed by WebPKI and Certificate Transparency {{RFC6962}}, or publishing a DNSSEC-signed DANE (`TLSA` / `TXT`) record binding the key thumbprint to the Endorser's domain.
2. **Transparency-Log Identity Binding**: Registering the Endorser's signing key within an independent SCITT Transparency Service Registration Policy {{RFC9943}} (or an OIDC-bound ephemeral signing certificate recorded in a public transparency log) so unauthorized key rotation leaves an auditable log entry.
3. **Self-Certifying / Decentralized Key Identifiers**: Anchoring signing keys via `did:web` or cryptographically chained Key Event Logs anchored to an independent external witness or timestamp service.
4. **Independent Evaluator Countersigning**: Having an Independent Evaluator Endorser trusted by the Verifier countersign the Primary Endorser's claims using `COSE_Sign` multi-signature envelopes or separate CoRIM conditional endorsements referencing the Primary Endorser's measurement triples.

### Distributed Verifier Committees (Multi-Verifier Quorums)

When a Relying Party delegates attestation appraisal to a remote Verifier rather than executing verification locally, relying on a single Verifier introduces a centralized trust point. The TMIF EAR extension (`ear-tmif-appraisal-map`) is topology-agnostic and supports **Distributed Verifier Committees** (`k-of-n` independent Verifiers collaboratively appraising identical Evidence, Reference Values, and TMIF Endorsements) without requiring a bespoke threshold-cryptography protocol within RATS:

* **Threshold-Signed EAR**: Committee members execute an external threshold signing scheme (e.g., threshold EdDSA or ECDSA) once `k` members agree on the appraised `ear-tmif-appraisal-map`, emitting a single standard `COSE_Sign1` {{RFC9052}} or `JWS` {{RFC7515}} EAR verified against the committee's joint trust anchor.
* **Multi-Signature or Quorum EAR Bundle**: Committee members independently sign the Attestation Result via `COSE_Sign` multi-signatures (or separate EAR tokens), and the Relying Party's local Appraisal Policy enforces that at least `k` distinct configured Verifier trust anchors agree on the `ear-tmif-appraisal-map` fields before releasing sensitive data.

## Selective Confidentiality for Restricted Submodules

Where submodule topologies or in-embargo mitigation descriptions contain proprietary IP intended only for NDA-bound Evaluators or enterprise Verifiers (`artifact_visibility == auditor_restricted`), Endorsers MAY encrypt detached submodule CMWs using `COSE_Encrypt` {{RFC9052}} or `JWE` {{RFC7516}} over mutually authenticated TLS (`mTLS`) {{RFC9846}}, while leaving top-level hash commitments and public vector bounds unencrypted.

## Freshness, Anti-Rollback, Channel Binding, and Mid-Window Falsification Signals

1. **Temporal Validity and Nonces**: Standalone Endorsements MUST carry both `issued_at` and `valid_until` (`tmif-timestamp`) and CoRIM packages MUST carry both `not-before` and `not-after` in `corim-validity-map`. Verifiers MUST reject any Endorsement that omits either timestamp, where `issued_at >= valid_until`, where the current time exceeds `valid_until`, or where the current time precedes `issued_at` beyond a bounded local clock-skew tolerance (RECOMMENDED maximum 300 seconds). When a Verifier supplies an interactive `nonce`, the Verifier MUST reject any response whose `nonce` is absent or does not match byte-for-byte. Transport sessions MUST bind Evidence/Attestation Results to the underlying encrypted channel (e.g., via TLS Exporter channel binding {{RFC9266}}) to prevent relay and diversion attacks.
2. **Superseded-but-Unexpired Endorsement Replay (Anti-Rollback)**: Standard signature and timestamp validation does not prevent a malicious relay or compromised endpoint from re-presenting an **older, superseded, but still unexpired** Endorsement (for example, replaying a prior `L4` declaration after a newer Endorsement downgraded the component to `L2` due to a broken build or vulnerability). To mitigate declaration-layer rollback:
   * Endorsers issuing updated declarations for an existing `system_identifier` SHOULD populate `supersedes` (carrying the cryptographic digest of the immediate predecessor Endorsement using canonical COSE Hash Algorithm IDs) and increment `sequence_number`.
   * Stateful Verifiers caching prior valid Endorsements for a `system_identifier` MUST reject any incoming Endorsement whose `sequence_number` is lower than a previously validated Endorsement or whose digest appears in a previously validated Endorsement's `supersedes` list.
   * Because predecessor linkage alone cannot protect a **cold-start Verifier** that has never observed the newer Endorsement, high-assurance deployments SHOULD pair short `valid_until` lifetimes with append-only transparency-log publication ({{I-D.laurie-scitt-tmif-profile}}) and/or asynchronous revocation feeds.
3. **Asynchronous Falsification & Lifecycle Revocation**: Static `valid_until` timestamps alone cannot alert Verifiers or Relying Parties if a claim is falsified mid-window-for example, if a log monitor detects an unlogged binary digest in production, a reproducible build or deterministic replay fails, or a hardware TEE vulnerability advisory lands prior to `valid_until`. Deployments SHOULD pair TMIF Endorsements with push/poll security event streams (such as signed Security Event Tokens {{RFC8417}} profiled over OpenID Shared Signals Framework or RATS endorsement revocation feeds) so Verifiers immediately downgrade `ear_tmif_appraisal` upon falsification discovery.

## Realistic Physical TEE Threat Boundaries

Standard server-class TEEs defend primarily against privileged host software and hypervisors and may not mitigate physical memory-bus interposition, side-channel analysis, or fault injection (e.g., `TEE.fail`, `BadRAM`, `wiretap.fail`). Primary Endorsers MUST explicitly set `in_scope = false` (or provide physical security assurance artifacts when `in_scope = true`) for `threat_category == "physical"` claims, and Verifiers MUST propagate `physical_attacks_in_scope` into EAR so Relying Parties are not misled about physical threat resilience.

# IANA Considerations

## Media Types

IANA is requested to register the following media types in the "Media Types" registry:

* `application/tmif+cbor`: Standalone CBOR-encoded TMIF Endorsement (`tmif-endorsement`).
* `application/tmif+json`: Standalone JSON-encoded TMIF Endorsement (`tmif-endorsement`).

## CoMID, JWT, and CWT Claim Registrations

IANA is requested to allocate standard claim identifiers (replacing the experimental negative keys `-70001` and `-70002` in Section 4) upon publication:

* In the **"CoMID Measurement Values Map"** registry (defined in Section 11.9 of {{I-D.ietf-rats-corim}}): register `tmif-claims` (integer key `TBD1`, value type `tmif-component-claims`).
* In the **"JSON Web Token Claims"** registry (defined in {{RFC7519}} and used by {{I-D.ietf-rats-ear}} Section 9.1): register claim name `ear_tmif_appraisal` (value type JSON object `ear-tmif-appraisal-map`).
* In the **"CBOR Web Token (CWT) Claims"** registry (defined in {{RFC8392}} and used by {{I-D.ietf-rats-ear}} Section 9.1): register claim key `TBD2` (`ear-tmif-appraisal`, value type CBOR map `ear-tmif-appraisal-map`).

## URN Sub-Namespace

IANA is requested to register the `urn:ietf:params:rats:tmif` URN sub-namespace in the "IETF URN Sub-namespace for Registered Protocol Parameter Identifiers" registry for standardized threat-category and component-role identifiers.

# Implementation Status

Note to RFC Editor: Please remove this section before publication (per {{RFC7942}}).

This section records the status of known implementations of the protocol defined by this specification at the time of posting of this Internet-Draft, and is based on a proposal described in {{RFC7942}}.

## GRASP TMIF Claimant and Evaluator

* **Organization**: CodeTonight (Pty) Ltd (Laurie Scheepers)
* **Implementation**: GRASP TMIF Claimant and Evaluator (`https://github.com/CodeTonight-SA/grasp/blob/main/docs/tmif.md`)
* **Description**: A signed standalone `tmif-endorsement` (`application/tmif+json` wrapped in EdDSA JWS, with verifying key bound at `https://codetonight.co.za/.well-known/jwks.json`) for an AI agent's public decision chain, and a standalone Python Evaluator (`tools/grasp-tmif-evaluate`) that validates signatures, freshness, rollback via `supersedes` and `sequence_number`, per-dimension verification basis, and byte-identical RFC 6962 Merkle replay over published record chains.
* **Maturity**: Prototype
* **Coverage**: `draft-laurie-rats-tmif-00`, JSON form with JWS (EdDSA): Sections 3.1 to 3.3, 4.2, 4.2.1, 6.1.1 (mechanism 1), and 6.3. The Evaluator re-derives `runtime_record_root` values from the published chain; it checks no anchor proof and no formal proof yet. Not implemented: CoRIM and EAR encodings (Sections 4.1, 4.3), CBOR and COSE, and the Signed Statements of {{I-D.laurie-scitt-tmif-profile}}.
* **Version Compatibility**: `-00` (tracking `-01`)
* **Licensing**: Evaluator and test vectors (`https://github.com/CodeTonight-SA/grasp/tree/main/docs/tmif/vectors`) Apache-2.0; GRASP AGPL-3.0
* **Contact**: Laurie Scheepers, through the repository above
* **Last Updated**: 2026-12-14

## TITAN Capital Forensics Dual-Draft Audit Suite

* **Organization**: TITAN Capital Forensics (Shady Ismail)
* **Description**: Self-contained formal verification and conformance suite (`tmif-profile-audit`) covering both this specification and {{I-D.laurie-scitt-tmif-profile}}, including strict RFC 8610 CDDL parsing (Rust `cddl` + `ed25519-compact`), Z3 SMT formal invariant proofs (Table 1 monotonicity, TCB opacity, witness quorum intersection, supersession DAG acyclicity, and digest registry harmonization), and deterministic CBOR / `COSE_Sign1` conformance vectors cross-checked against `draft-ietf-rats-corim-12` and `draft-ietf-rats-ear-07`.
* **Maturity**: Conformance validator and formal proof suite driving `-01` alignment.

--- back

# Acknowledgments
{:numbered="false"}

The authors thank Kathleen Moriarty, Ned Smith, Thomas Fossati, Henk Birkholz, Yogesh Deshpande, Daniel Masny, Mike Ounsworth, John Geater, Shalini Sharma, Zhang Jun, Muhammad Usama Sardar, and Tom Sato for their detailed architectural feedback at IETF 127 in San Francisco, which motivated factoring the RATS endorsement/appraisal model and the SCITT supply-chain transparency profile into separate specifications.

The authors thank Laurie Scheepers (CodeTonight / GRASP) for publishing the first independent live JWS Claimant and Evaluator implementation and contributing `-01` feedback on JSON nested-map keys, disambiguating build-layer vs. record-layer tiers, privacy-redacted record bundles, and per-dimension verification basis; Todd Kirton (`corebondtech`) for identifying the scalar `verification_basis` scope ambiguity through independent reproduction against GRASP; Shady Ismail (TITAN Capital Forensics) for his dual-draft RFC 8610 CDDL audit, upstream CoRIM/EAR registry alignment, Z3 formal verification of Table 1 monotonicity and TCB opacity rules, and wire-type harmonization patches; and Jie Cai (OPPO / OPLUS) for multi-node topology completeness (`total_tcb_node_count`), inter-node channel security, controlled external I/O, federated third-party model verification, and Distributed Verifier Committee feedback. The authors also thank Konrad Gruszka, Laurent Lemonnier, Thomas Meister, Songbo Bu, Staford Titus Selvaraj, Justin Dobson, Pablo Etcheverry, Nicholas Michael Kornoelje, Tiago Pinto, Dick Brooks, Steven Mih, and Robin Bryce for cross-WG review across RATS and SCITT.
