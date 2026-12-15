---
title: "Transparency Metadata Endorsements and Appraisal Claims for Remote Attestation (TMIF)"
abbrev: "RATS-TMIF"
category: info

docname: draft-laurie-rats-tmif-00
submissiontype: IETF
number:
date: 2026-11-30
consensus: true
v: 3
replaces: draft-laurie-tmif


# Add this block to override and silence the automatic Git-tracker scanner:
venue:
  group: "Remote ATtestation ProcedureS (RATS)"
  mail: "rats@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/rats/"
  repo: false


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
  RFC7515:
  RFC7516:
  RFC8174:
  RFC8610:
  RFC9052:
  RFC9266:
  RFC9334:
  RFC9846:
  RFC9999:
  I-D.ietf-rats-corim:
  I-D.ietf-rats-ear:
  I-D.ietf-rats-ar4si:

informative:
  RFC6962:
  RFC7638:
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
    date: 2026-11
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

--- note_About_This_Document

This note is to be removed before publishing as an RFC.

Status information for this document may be found at <https://datatracker.ietf.org/doc/draft-laurie-rats-tmif/>.

Discussion of this document takes place on the Remote ATtestation ProcedureS (RATS) Working Group mailing list (`mailto:rats@ietf.org`), which is archived at <https://mailarchive.ietf.org/arch/browse/rats/>.

Source for this draft and an issue tracker can be found at <https://github.com/sarahdeh/draft-TMIF>.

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

TMIF therefore defines a normative **5-Dimension Transparency Vector** as its primary data structure, accompanied by an optional deterministic mapping to **Derived Transparency Profile Tiers** for compact policy expression.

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

## Optional Derived Profile Tiers (`L0` through `L5`)

For backward compatibility with policy frameworks that express coarse monotonicity thresholds, a Verifier MAY compute a derived profile tier from a component's `transparency-vector` only when *all* minimum vector predicates in {{tab-derived-tiers}} are satisfied. Both build-layer software artifacts (`reproducible_build`) and runtime record-layer artifacts (`deterministic_replay`) can satisfy `L4`:

| Tier | Code | Minimum Vector Predicates Required |
| :--- | :--- | :--- |
| **L0** | `0` | Default when `L1a` predicates are not met (opaque / unlogged). |
| **L1a** | `1` | `log_assurance >= unwitnessed_log` AND `artifact_visibility >= digest_only` *(Operator-logged digest without 3P witnesses)*. |
| **L1b** | `2` | `log_assurance == witnessed_log` AND `artifact_visibility >= digest_only` *(Witness-quorum or externally anchored digest; binary/records may remain proprietary)*. |
| **L2** | `3` | `L1b` + (`artifact_visibility >= public_binary` OR (`artifact_visibility == auditor_restricted` AND `verification_rigor >= independent_audit`)). |
| **L3** | `4` | `L1b` + `artifact_visibility == public_source` + `disclosure_timing >= embargoed_retrospective`. |
| **L4 (Build Layer)** | `5` | `L3` + `disclosure_timing == pre_deployment` + `refval_reproducibility == reproducible_build` *(Software build reproducibly compiled from public source)*. |
| **L4 (Record Layer)** | `5` | `L1b` + `artifact_visibility >= public_binary` + `disclosure_timing >= embargoed_retrospective` + `refval_reproducibility == deterministic_replay` *(Runtime record chain whose Merkle root/anchor is byte-identically re-derivable by any third party)*. |
| **L5** | `6` | `L4` + `verification_rigor >= formal_impl_proof` *(North Star tier for critical microkernels/guards)*. |
{: #tab-derived-tiers title="Deterministic Mapping from Vector to Derived Profile Tiers"}

*Note on Record-Layer L4*: Earlier revisions mapped `L4` exclusively to reproducible software builds with SLSA provenance, forcing runtime record-layer Claimants (such as deployed AI agents publishing chained, externally anchored decision logs) to under-claim at `L3` even when their root commitments are byte-identically re-derivable by any third party. Recognizing `deterministic_replay` alongside `reproducible_build` ensures record-layer components earn `L4` based on mechanical falsifiability without weakening build-layer requirements.

## Asserted vs. Mechanically Demonstrable Claims

A valid cryptographic signature from a Primary Endorser proves authenticity of the declaration, **not** truth of the underlying transparency claim. Implementations SHOULD strictly distinguish between two evidentiary classes without requiring separate wrapper schemas:

1. **Self-Asserted Claims**: Claims whose truth cannot be checked purely by deterministic computation over published artifacts-for example, `governance-claims`, `auditor_restricted` NDA reviews, or unverified `transparency-vector` values declared solely by a Primary Endorser. Such claims rely on Independent Evaluator Endorser corroboration or institutional trust.
2. **Mechanically Demonstrable Claims**: Claims that survive or fail refutation mechanically when any third party executes a deterministic check over published artifacts-such as verifying a `witnessed_log` COSE Receipt {{RFC9942}}, reproducing a binary digest via `reproducible_build`, executing a byte-identical `deterministic_replay` of a chained runtime record bundle against an external Merkle anchor, or running a proof checker over a `formal_impl_proof` artifact.

Verifiers and Evaluators **MUST NOT** treat a Primary Endorser's self-asserted `transparency-vector` or `derived-tier` as verified solely on the basis of signature validation. Where a claim class is mechanically demonstrable, Verifiers SHOULD either execute the deterministic verification directly or require signed corroboration from an Independent Evaluator / Rebuilder Endorser, and SHOULD record the evidentiary basis in `ear-tmif-appraisal-map.verification-basis` (`self_asserted`, `auditor_corroborated`, or `mechanically_verified`) so Relying Parties can differentiate unverified declarations from mechanically checked facts.

## Separation of Transparency from Common Criteria Assurance Levels

Transparency (falsifiability by external parties) and Evaluation Assurance (rigor of design/testing review, such as Common Criteria `EAL1` through `EAL7` {{ISO15408}}) are distinct axes that MUST NOT be conflated:

* A proprietary hardware security module or TEE microcode certified at Common Criteria `EAL6+` has high `verification_rigor` (`independent_audit` with `assurance_profile = "urn:iso:std:iso-iec:15408:eal6"`), yet its `artifact_visibility` may remain `auditor_restricted` or `digest_only` rather than `public_source`.
* Conversely, an open-source, reproducibly built sandbox (`artifact_visibility = public_source`, `refval_reproducibility = reproducible_build`) offers maximal public falsifiability even if it has not undergone a formal Common Criteria Protection Profile evaluation.

Carrying `assurance_profile` alongside `verification_rigor` allows Verifiers to reuse established certification semantics (Common Criteria, GlobalPlatform, FIPS 140-3) without distorting public transparency claims.

# Normative Data Formats and RATS Bindings

To integrate seamlessly into existing RATS pipelines while supporting greenfield deployments, TMIF defines three normative CDDL {{RFC8610}} representations:

1. **CoRIM Extension (`draft-ietf-rats-corim`)**: Carries TMIF claims inside CoMID `endorsed-triple-record` and `conditional-endorsement-triple-record` structures.
2. **EAR Appraisal Extension (`draft-ietf-rats-ear`)**: Carries Verifier-appraised transparency vectors and TCB opacity indicators in Attestation Results.
3. **Standalone CMW-Compatible TMIF Endorsement (`RFC 9999`)**: Self-contained CBOR or JSON Endorsement structure for composite system hierarchies and independent open-source Claimants/Endorsers.

## CoRIM Endorsement and Conditional Endorsement Binding

### Relationship to Native CoRIM Layers

Concise Reference Integrity Manifests (CoRIM) {{I-D.ietf-rats-corim}} already provide native structures (`reference-triple-record`, `endorsed-triple-record`, `environment-map`, and `measurement-values-map`) for conveying hardware, firmware, bootloader, and OS/application reference digests, **application/binary signing keys and signer identities**, and security version numbers (SVNs). TMIF does **not** duplicate CoRIM's measurement, application-signature, or environment identification layers; Verifiers evaluating binary or package code signatures SHOULD bind those signer identities directly via native CoRIM cryptographic key measurements. Instead, TMIF extends CoRIM's endorsed claims to express *falsifiability metadata* not covered by base CoRIM: artifact visibility, disclosure/embargo timing, reference-value build or record-replay reproducibility, witnessed log anchors, physical TEE threat boundaries, and governance controls.

### CoRIM CDDL Extension

When carried inside a CoMID (`concise-mid-tag`), TMIF extends `$$measurement-values-map-extension` so transparency claims can be asserted directly in an `endorsed-triple-record` or conditionally activated via a `conditional-endorsement-triple-record` only when live runtime Evidence (including TEE quotes and runtime event logs) matches specified `stateful-environment-record` conditions:

~~~~ cddl
; Extension to draft-ietf-rats-corim measurement-values-map
$$measurement-values-map-extension //= (
  ? &(tmif-claims: -70001) => tmif-component-claims
)

tmif-component-claims = {
  &(component-role: 1): component-role-type,
  &(vector: 2): transparency-vector-map,
  ? &(derived-tier: 3): 0..6,
  ? &(mitigated-threats: 4): [ + mitigation-claim-map ],
  ? &(governance-claims: 5): [ + governance-claim-map ],
  ? &(supply-chain-receipts: 6): [ + supply-chain-anchor ],
  * $$tmif-component-extension
}

component-role-type = &(
  foundational-tcb: 1,        ; Silicon RoT, TEE ucode, VM FW
  isolation-guardrail: 2,     ; Sandbox, egress proxy, key broker
  application-logic: 3,       ; Confidential service / agent
  opaque-data-payload: 4,     ; Confined weights / datasets
  untrusted-host: 5,          ; Outside TCB isolation boundary
  federated-remote-service: 6 ; Independently attested 3P TEE
) / int / tstr

transparency-vector-map = {
  ; 0=none, 1=unwitnessed, 2=witnessed
  &(log-assurance: 1): 0..2,
  ; 0=none, 1=digest, 2=auditor, 3=bin, 4=src
  &(artifact-visibility: 2): 0..4,
  ; 0=never, 1=audit, 2=embargoed, 3=pre-deploy
  &(disclosure-timing: 3): 0..3,
  ; Required when disclosure-timing == 2
  ? &(max-embargo-seconds: 4): uint,
  ; 0=rvp, 1=attested, 2=repro-build, 3=replay
  &(refval-reproducibility: 5): 0..3,
  ; 0=unverified .. 4=formal-impl
  &(verification-rigor: 6): 0..4,
  ; e.g., ISO 15408 EAL / Protection Profile URNs
  ? &(assurance-profiles: 7): [ + uri-or-urn ]
}

mitigation-claim-map = {
  &(threat-id: 1): uri-or-urn,
  ? &(threat-category: 2): "stride" / "physical" /
                           "policy_governance" /
                           "runtime_behavior" / tstr,
  ; Explicit false when physical attacks are out of scope
  &(in-scope: 3): bool,
  ? &(description: 4): tstr,
  ? &(vector-override: 5): transparency-vector-map,
  ; Build artifacts OR runtime record replay bundles
  ? &(artifacts: 6): [ + uri-or-urn ],
  * $$tmif-mitigation-extension
}

governance-claim-map = {
  &(policy-id: 1): uri-or-urn,
  ? &(jurisdiction: 2): tstr,
  &(enforcement-mechanisms: 3): [ + tstr ],
  ? &(artifacts: 4): [ + uri-or-urn ]
}

supply-chain-anchor =
  uri-or-urn /                ; Log entry, repo, replay, or proof
  bstr .cbor any              ; COSE Receipt (RFC 9942) / CMW

uri-or-urn = tstr
~~~~
{: #fig-corim-cddl title="CDDL for CoRIM TMIF Extension"}

Using CoRIM's `conditional-endorsement-triple-record`, an Independent Evaluator Endorser or Verifier-trusted RVP can express rules of the form: *"IF the Attester's environment-map and runtime event logs match CPU TEE firmware SVN >= X AND sandbox binary digest == H_sandbox, THEN endorse `isolation-guardrail` with `transparency-vector = {log: 2, visibility: 4, timing: 3, repro: 2, rigor: 3}`."*

### Build-Time vs. Runtime Behavioral Artifacts

When `mitigation-claim-map` addresses threats regarding how a model or service binary was constructed, `artifacts` URIs typically point to source repositories, build recipes, SLSA provenance, or audit reports. By contrast, threats regarding **what a deployed AI agent or dynamic service did at runtime** (e.g., recording decisions, beliefs, policy checks, or external actions) have no build-time artifact unless the runtime emits tamper-evident records. For `threat-category == "runtime_behavior"` claims, Endorsers SHOULD populate `artifacts` with URIs pointing to tamper-evident runtime record bundles (such as chained decision/event logs, leaf hashes, manifests, and external Merkle anchor proofs) so Evaluators can test claims via `deterministic_replay`.

## Standalone TMIF Endorsement Representation (CMW / JSON / CBOR)

For heterogeneous distributed topologies (e.g., a CPU TEE coordinating over an attested channel with a GPU/TPU accelerator TEE or invoking a federated third-party model) or independent open-source Claimants/Endorsers publishing signed metadata wrapped in a RATS Conceptual Message Wrapper (CMW) {{RFC9999}}, `COSE_Sign1` {{RFC9052}}, or `JWS` {{RFC7515}}, the standalone `tmif-endorsement` structure is defined as follows using `JC<text, int>` labels compatible with both JSON and CBOR:

~~~~ cddl
JC<T, I> = T / I

tmif-endorsement = {
  JC<"tmif_version", 1>: "0.3.0",
  JC<"system_identifier", 2>: uri-or-urn,
  JC<"system_version", 3>: tstr,
  JC<"issued_at", 4>: time-rfc3339,
  JC<"valid_until", 5>: time-rfc3339,
  ? JC<"nonce", 6>: bstr / tstr,
  ? JC<"total_tcb_node_count", 7>: uint,
  JC<"components", 8>: [ + tmif-component-node ],
  ? JC<"governance_claims", 9>: [ + governance-claim-map ],
  ? JC<"endorsement_id", 10>: uri-or-urn / bstr,
  ? JC<"supersedes", 11>: [ + digest-entry ],
  ? JC<"sequence_number", 12>: uint,
  ? JC<"inter_component_channels", 13>:
    [ + channel-binding-claim ],
  * $$tmif-endorsement-extension
}

tmif-component-node = {
  JC<"component_identifier", 1>: uri-or-urn,
  JC<"component_version", 2>: tstr,
  JC<"component_role", 3>: component-role-type,
  ? JC<"reference_measurements", 4>: [ + digest-entry ],
  JC<"transparency_vector", 5>: transparency-vector-map,
  ? JC<"derived_tier", 6>: 0..6,
  ? JC<"claims", 7>: [ + mitigation-claim-map ],
  ? JC<"supply_chain_receipts", 8>: [ + supply-chain-anchor ],
  ? JC<"submodules", 9>: [ + tmif-component-node ],
  ; For federated-remote-service nodes
  ? JC<"remote_endorsement_uri", 10>: uri-or-urn,
  * $$tmif-node-extension
}

channel-binding-claim = {
  JC<"source_component_id", 1>: uri-or-urn,
  JC<"target_component_id", 2>: uri-or-urn,
  JC<"protocol", 3>: "ra_tls_1_3" / "noise_attested" /
                     "pcie_tdisp" / tstr,
  ? JC<"attested_mutual", 4>: bool,
  ; Measured policy for external I/O proxy
  ? JC<"egress_policy_digest", 5>: digest-entry
}

digest-entry = {
  JC<"alg", 1>: int / tstr,   ; COSE / Named Hash Algorithm ID
  JC<"val", 2>: bstr / tstr,  ; Reference Value or root digest
  ? JC<"measurement_source", 3>: "tee_quote" / "event_log" /
                                 "config_manifest" /
                                 "runtime_record_root" / tstr
}

time-rfc3339 = tstr
~~~~
{: #fig-standalone-cddl title="CDDL for Standalone Composite TMIF Endorsement"}

### Normative Freshness and Chaining Field Definitions

To prevent ambiguity across static and interactive implementations, the following fields in `tmif-endorsement` have strict semantics:

* **`issued_at` (REQUIRED)**: {{RFC3339}} UTC timestamp indicating when the Endorsement was generated and signed. It MUST NOT be omitted; a Verifier MUST reject any standalone `tmif-endorsement` lacking `issued_at`. (When TMIF claims are carried inside CoRIM {{I-D.ietf-rats-corim}}, the enclosing `corim-validity-map` MUST likewise populate both `not-before` and `not-after`.)
* **`valid_until` (REQUIRED)**: {{RFC3339}} UTC timestamp indicating the latest time at which the Endorsement may be accepted. `valid_until` MUST be strictly later than `issued_at`.
* **`nonce` (OPTIONAL)**: Cryptographic freshness challenge (minimum 64 bits of entropy; 128 bits RECOMMENDED). `nonce` SHOULD be omitted in statically published, cacheable Endorsements (where freshness is governed by `issued_at`, `valid_until`, and supersession/log checks), and MUST be echoed verbatim when generated in response to an interactive Verifier challenge.
* **`endorsement_id` (OPTIONAL)**: Unique identifier for this Endorsement instance (e.g., a URN or UUID) used for cross-referencing by audit endorsements or revocation signals.
* **`supersedes` (OPTIONAL)**: One or more cryptographic digests (`digest-entry`) of the serialized signed Endorsement document(s) immediately superseded by this Endorsement, forming a hash-linked declaration chain analogous to predecessor linkage in tamper-evident record logs.
* **`sequence_number` (OPTIONAL)**: Strictly monotonically increasing unsigned integer per `system_identifier` and Endorser key, enabling Verifiers to detect replay of older, unexpired Endorsements.

## EAR Attestation Results Appraisal Extension

After appraising runtime Evidence and event logs against Reference Values and TMIF Endorsements, the RATS Verifier conveys the appraised transparency posture to the Relying Party inside an EAT Attestation Result (EAR) {{I-D.ietf-rats-ear}} alongside the AR4SI Trustworthiness Vector {{I-D.ietf-rats-ar4si}}:

~~~~ cddl
; Extension to draft-ietf-rats-ear submod appraisal map
$$ear-appraisal-extension //= (
  ? &(ear-tmif-appraisal: -70002) => ear-tmif-appraisal-map
)

ear-tmif-appraisal-map = {
  &(foundational-tcb-transparent: 1): bool,
  &(all-tcb-nodes-attested: 2): bool,
  &(effective-guardrail-vector: 3): transparency-vector-map,
  ? &(effective-guardrail-tier: 4): 0..6,
  ? &(minimum-tcb-tier: 5): 0..6,
  ? &(physical-attacks-in-scope: 6): bool,
  ? &(unattested-or-opaque-components: 7): [ + uri-or-urn ],
  ? &(verification-basis: 8): "self_asserted" /
                              "auditor_corroborated" /
                              "mechanically_verified" / tstr
}
~~~~
{: #fig-ear-cddl title="CDDL for EAR Transparency Appraisal Claims"}

# Verifier Appraisal Policy Considerations

## Heterogeneous Systems, Multi-Node Topology, and the Combinatorics Problem

Production cloud and edge systems-such as confidential AI inference clusters-comprise dozens of hardware, firmware, sandbox, egress-proxy, and model components with inherently heterogeneous transparency profiles. Requiring every component in a system to achieve `L5` (`formal_impl_proof` + `public_source`) creates an intractable combinatorics problem and is incompatible with proprietary silicon microcode or commercial machine-learning weights.

Rather than mandating a single naive global minimum across non-critical components, Verifier Appraisal Policies SHOULD evaluate transparency vectors **by `component-role`** while strictly enforcing topology completeness and channel security:

1. **Isolation Guardrail Dominance (`isolation-guardrail`)**: If an application binary or model weight (`opaque-data-payload`, e.g., `digest_only` + `witnessed_log` / `L1b`) is strictly confined inside a zero-egress sandbox or L7 proxy (`isolation-guardrail`) whose runtime measurement is attested and whose transparency vector satisfies `public_source` + `reproducible_build` (`L4`), the Verifier MAY appraise data-exfiltration mitigations at the guardrail's `L4` level, provided the sandbox boundary itself is verified by runtime Evidence.
2. **Controlled External I/O Enforcement**: Where a confidential workload must initiate outbound network requests (for example, fetching public internet data for retrieval-augmented generation or invoking external tools), all external I/O MUST traverse an attested `isolation-guardrail` egress proxy whose domain allow-lists, PII redaction / data-minimization rules, or IP-blinding relay bindings are measured in the Attester's runtime event log (`config_manifest` / `egress_policy_digest`) and referenced in `mitigation-claim-map`. Direct, unmediated external network egress from application logic invalidates containment claims.
3. **Multi-Node Completeness (`total_tcb_node_count`), Link Security, and Unverified-Node Downgrade**: Where plaintext user data traverses multiple nodes (e.g., CPU TEE host to GPU/TPU TEE accelerator), the Verifier MUST verify Evidence and mutually attested `inter_component_channels` (such as RA-TLS 1.3 {{RFC9266}}, mutually attested Noise, or hardware PCIe TDISP/IDE bound to each node's attested ephemeral public key) across *all* `total_tcb_node_count` nodes in the TCB graph. If any node is omitted, unattested, or reachable over an unattested link, the Verifier MUST set `all-tcb-nodes-attested = false` and list the missing or unverified nodes in `unattested-or-opaque-components`. Crucially, when `all-tcb-nodes-attested == false`, the Verifier **MUST NOT** summarize overall system security as the minimum tier of only the attested subset; effective transparency for any data path traversing an unattested or insecure node drops **below** the lowest evaluated tier to `L0` (unverified).
4. **Federated Third-Party Model and Service Invocation**: When an attested system (System A, e.g., an OEM agent backend) invokes a third-party model hosted remotely by another organization (System B) rather than confining model weights locally as an `opaque-data-payload`, System A MUST act as a chained RATS Relying Party/Verifier over a mutually attested channel (`inter_component_channels`), verifying System B's runtime Evidence against System B's own signed TMIF Endorsement (linked via `remote_endorsement_uri`) or EAR. System B MUST be declared as a `federated-remote-service` node and counted within `total_tcb_node_count`; forwarding plaintext user data from an attested front-end to an unattested third-party model MUST cause `all-tcb-nodes-attested = false` (preventing "TEE laundering").

## Foundational TCB and VM Firmware Opacity Rule

A Relying Party cannot make an informed trust decision if guest workloads claim high transparency while underlying platform firmware is opaque:

* If any component with `component-role == foundational-tcb` (including TEE microcode Loader, virtual machine firmware / SVSM / vBIOS, or early-boot runtime event log root) has `artifact_visibility == none` or lacks verified Reference Values matching the Attester's Evidence/event logs, the Verifier MUST set `foundational-tcb-transparent = false` in `ear-tmif-appraisal-map` and list the opaque layer in `unattested-or-opaque-components`.
* Additionally, when `foundational-tcb-transparent == false`, the Verifier SHOULD cap the AR4SI `hardware` or `executables` trustworthiness claim outside the highest Affirming tier (or mark Warning per local policy) so Relying Parties cannot mistake an `L4` guest container on an opaque hypervisor/firmware base for a fully transparent TCB.

## Normative Walkthrough: Client Device Egress Gate

Consider a mobile handset acting as a Relying Party before sending ambient personal context to a remote cloud AI service:

1. The handset initiates a TLS 1.3 {{RFC9846}} session and receives (via RATS Passport or Background-Check topology) an EAR token bound to the TLS channel {{RFC9266}}.
2. The handset's local **Appraisal Policy for Attestation Results** verifies:
   * Standard AR4SI trustworthiness claims (`instance-identity`, `hardware`, `executables`, `configuration`) are Affirming;
   * `ear-tmif-appraisal.all-tcb-nodes-attested == true`;
   * `ear-tmif-appraisal.foundational-tcb-transparent == true` (or explicitly accepted under a known hardware vendor Common Criteria `assurance-profile`);
   * `ear-tmif-appraisal.verification-basis` is `mechanically_verified` or `auditor_corroborated` (not merely `self_asserted`); and
   * `ear-tmif-appraisal.effective-guardrail-vector` meets the OS policy floor (for example, `log-assurance == witnessed_log`, `refval-reproducibility >= attested_builder`, and egress sandbox `artifact-visibility == public_source`).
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

1. **Temporal Validity and Nonces**: Standalone Endorsements MUST carry both `issued_at` and `valid_until` {{RFC3339}} (and CoRIM packages MUST carry both `not-before` and `not-after` in `corim-validity-map`). Verifiers MUST reject any Endorsement that omits either timestamp, where `issued_at >= valid_until`, where the current time exceeds `valid_until`, or where the current time precedes `issued_at` beyond a bounded local clock-skew tolerance (RECOMMENDED maximum 300 seconds). When a Verifier supplies an interactive `nonce`, the Verifier MUST reject any response whose `nonce` is absent or does not match byte-for-byte. Transport sessions MUST bind Evidence/Attestation Results to the underlying encrypted channel (e.g., via TLS Exporter channel binding {{RFC9266}}) to prevent relay and diversion attacks.
2. **Superseded-but-Unexpired Endorsement Replay (Anti-Rollback)**: Standard signature and timestamp validation does not prevent a malicious relay or compromised endpoint from re-presenting an **older, superseded, but still unexpired** Endorsement (for example, replaying a prior `L4` declaration after a newer Endorsement downgraded the component to `L2` due to a broken build or vulnerability). To mitigate declaration-layer rollback:
   * Endorsers issuing updated declarations for an existing `system_identifier` SHOULD populate `supersedes` (carrying the cryptographic digest of the immediate predecessor Endorsement) and increment `sequence_number`.
   * Stateful Verifiers caching prior valid Endorsements for a `system_identifier` MUST reject any incoming Endorsement whose `sequence_number` is lower than a previously validated Endorsement or whose digest appears in a previously validated Endorsement's `supersedes` list.
   * Because predecessor linkage alone cannot protect a **cold-start Verifier** that has never observed the newer Endorsement, high-assurance deployments SHOULD pair short `valid_until` lifetimes with append-only transparency-log publication ({{I-D.laurie-scitt-tmif-profile}}) and/or asynchronous revocation feeds.
3. **Asynchronous Falsification & Lifecycle Revocation**: Static `valid_until` timestamps alone cannot alert Verifiers or Relying Parties if a claim is falsified mid-window-for example, if a log monitor detects an unlogged binary digest in production, a reproducible build or deterministic replay fails, or a hardware TEE vulnerability advisory lands prior to `valid_until`. Deployments SHOULD pair TMIF Endorsements with push/poll security event streams (such as signed Security Event Tokens {{RFC8417}} profiled over OpenID Shared Signals Framework or RATS endorsement revocation feeds) so Verifiers immediately downgrade `ear-tmif-appraisal` upon falsification discovery.

## Realistic Physical TEE Threat Boundaries

Standard server-class TEEs defend primarily against privileged host software and hypervisors and may not mitigate physical memory-bus interposition, side-channel analysis, or fault injection (e.g., `TEE.fail`, `BadRAM`, `wiretap.fail`). Primary Endorsers MUST explicitly set `in-scope = false` (or provide physical security assurance artifacts when `in-scope = true`) for `threat-category == "physical"` claims, and Verifiers MUST propagate `physical-attacks-in-scope` into EAR so Relying Parties are not misled about physical threat resilience.

# IANA Considerations

## Media Types

IANA is requested to register the following media types in the "Media Types" registry:

* `application/tmif+cbor`: Standalone CBOR-encoded TMIF Endorsement (`tmif-endorsement`).
* `application/tmif+json`: Standalone JSON-encoded TMIF Endorsement (`tmif-endorsement`).

## CoRIM and EAR CBOR Map Keys

IANA is requested to allocate standard integer map keys (replacing the experimental negative keys `-70001` and `-70002` in Section 4) in the respective CoRIM `measurement-values-map` and EAR appraisal extension registries upon publication:

* `tmif-claims` (TBD1) in the CoRIM Measurement Values Map registry.
* `ear-tmif-appraisal` (TBD2) in the EAR Appraisal Extension registry.

## URN Sub-Namespace

IANA is requested to register the `urn:ietf:params:rats:tmif` URN sub-namespace in the "IETF URN Sub-namespace for Registered Protocol Parameter Identifiers" registry for standardized threat-category and component-role identifiers.

--- back

# Acknowledgments
{:numbered="false"}

The authors thank Kathleen Moriarty, Ned Smith, Thomas Fossati, Henk Birkholz, Yogesh Deshpande, Daniel Masny, Mike Ounsworth, John Geater, Shalini Sharma, Zhang Jun, Muhammad Usama Sardar, and Tom Sato for their detailed architectural feedback at IETF 127 in San Francisco, which motivated factoring the RATS endorsement/appraisal model and the SCITT supply-chain transparency profile into separate specifications. The authors also thank Laurie Scheepers (CodeTonight / GRASP) for early JWS reference-Claimant implementation feedback on runtime record-layer replay, out-of-band key binding, freshness constraints, and superseded-endorsement rollback protection, and Jie Cai (OPPO / OPLUS) for multi-node topology completeness (`total_tcb_node_count`), inter-node channel security, controlled external I/O, federated third-party model verification, and Distributed Verifier Committee feedback.
