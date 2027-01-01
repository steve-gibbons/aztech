# Coordinated publication-readiness plan

**Snapshot date:** 2026-12-31  
**Portfolio home:** `steve-gibbons/aztech`, branch `main`  
**Scope:** Readiness assessment and sequencing for canonical LORE, RACP, RAAD, and STRATA. This plan does not change repository visibility, publish private source, select licenses, accept drafts, or authorize releases.

## Objective

Prepare useful public introductions and appropriately curated public editions of all four projects. Make substantive work visible sooner while accurately distinguishing a project's maturity, evidence, limitations, and publication state.

## Portfolio presentation

The four private project previews remain non-interactive and do not disclose repository URLs. Their maturity labels are separate from the shared “Coming soon” availability label:

| Project | Maturity shown | Publication approach |
|---|---|---|
| LORE | Experimental / provisional | Curated public edition; preserve the distinction between the canonical governed corpus and the existing public draft. |
| RACP | Design draft | Public protocol introduction and adoption examples after licensing and validation gaps are addressed or explicitly disclosed. |
| RAAD | Early methodology draft | Publish a clearly labelled trial edition with practical examples and independent practitioner feedback. |
| STRATA | Working specification draft | Publish a pinned experimental specification package with implementation, interoperability, security-boundary, and test evidence. |

## Readiness findings and next work

### LORE

**Current evidence:** Canonical repository README identifies the project as experimental/provisional and not production-ready. The full corpus is being consolidated under `SOURCE/`. Known findings remain published. `GOVERNANCE-LOCKIN.action.md` is open and assigns the owner sole authority. The v1.0.0 license transition is gated on governance formation, named participants and succession, a functioning organization, and accepted rights/responsibilities.

**Recommended public package:** A curated, spoiler-safe orientation to the architecture, terminology, selected representative records, reviewer workflow, validation approach, known limitations, and roadmap. Keep canonical-only governance records, raw intake, private working drafts, and internal operational material out of the public edition unless explicitly reviewed and cleared.

**Prerequisites:** Owner-led resolution of the governance/licensing gate; corpus inventory and source selection; provenance and rights review; consistency review between canonical and public draft; security/privacy review of examples and metadata; clear public contribution/review expectations.

**Authority boundary:** LORE AGENTS.md prohibits agents from pushing, merging, publishing, signing, tagging, or promoting artifacts. This assessment does not modify LORE. All publication actions remain owner-controlled.

### RACP

**Current evidence:** README calls RACP a design draft, not a published standard; no normative wire format, schema, workflow, or assurance profile has been selected. The four semantic building blocks and authority boundaries are documented. PLAN.md leaves real interrupted/concurrent-work testing, a non-GitHub adapter test, validation, independent-reader work, license/versioning, and first publication open. No license is implied by the draft.

**Recommended public package:** A clearly labelled design-draft site or public repository containing the problem statement, four semantic building blocks, non-goals and authority invariants, a compact adoption guide, worked examples, adapter limitations, validation status, and change history. Keep schemas and mandatory wire formats deferred until semantics and evidence justify them.

**Prerequisites:** Select an explicit license; define versioning and change policy; close or explicitly document independent-reader limitations; test interrupted/concurrent work and at least one non-GitHub representation; publish validation cases and known limitations; ensure examples do not imply authority or enforcement.

### RAAD

**Current evidence:** AGENTS.md and README identify RAAD.md as an AI-authored first draft supplied by the owner, for trial rather than adopted method text. The seven-step method is intentionally lightweight and must not become an orchestration, authorization, identity, or enforcement system. The next stated milestone is practical testing by unfamiliar agents.

**Recommended public package:** A small trial edition with the seven-step overview, concise field guide, realistic examples, a short “what RAAD is not” section, and a feedback route. Preserve attribution and draft provenance. Do not present the methodology as validated or adopted.

**Prerequisites:** Confirm attribution and publication rights; choose a license; run several unfamiliar-agent trials and at least one human practitioner review; record where the method helps, where it adds overhead, and what should be removed; distinguish candidate revisions from adopted text.

### STRATA

**Current evidence:** Current specification is draft-author-strata-10, intended experimental. README and AGENTS.md say it is a working draft and not frozen. The wire format provides content integrity but not publisher authentication or rollback protection. The publication-test record says all four publication tests remain incomplete; evidence includes a second reader and corpus/HTTP work, but does not establish all pass criteria. A PQC signature-profile spike is experimental, not an adopted profile.

**Recommended public package:** A pinned experimental specification, reference implementation and reproducible test instructions, archive examples, interoperability/evidence reports, threat model, explicit security limitations, and a roadmap. Keep experimental profiles and PQC work clearly separate from the core wire-format claims.

**Prerequisites:** Complete or explicitly accept shortfalls in all four publication tests; refresh and reconcile current reader/CI evidence; resolve normative references and durability procedure; complete failure-registry mapping; document publisher-authentication and rollback limitations; select a license and submission/versioning strategy.

## Cross-project sequence

1. **Preparation (now):** Maintain accurate portfolio descriptions and maturity labels; prepare project-specific public-package inventories and exclusions.
2. **Early visibility:** Prioritize LORE and RACP introductions and curated material, while preserving their experimental/draft status and resolving their respective governance/licensing constraints.
3. **Parallel validation:** Run RAAD practitioner trials and RACP cross-context tests; continue STRATA's publication tests and LORE's corpus/governance work.
4. **Release decisions:** For each project separately, owner reviews the proposed public package, license, source selection, security/privacy implications, and remaining limitations before any visibility change or release.

## Completion conditions for this assessment

- Each project's current maturity and principal publication blockers are documented from its authoritative repository records.
- Public portfolio previews distinguish maturity from publication availability.
- No private repository is made public, no private URL is exposed, and no project license or normative status is inferred.
- The next action for each project is specific and reviewable.

## Evidence and limitations

Snapshot based on repository README and governing instructions, RACP PLAN/requirements/charter, LORE AGENTS/governance action/known findings, RAAD AGENTS/README/draft, and STRATA AGENTS/README/HANDOVER/BASELINE/WORK-PLAN/PUBLICATION-TESTS/draft -10 as inspected on 2026-12-31. This is a readiness assessment, not a full content, legal, privacy, security, or independent technical audit. Repository content may change after this snapshot.
