# Repository IP and Licence Inventory — Initial Pass

**Status:** Initial repository-level inventory; incomplete file-level rights audit.  
**Home:** steve-gibbons/aztech, `stewardship/`  
**Purpose:** Establish a traceable starting point for future IP stewardship and licensing decisions.  
**Important:** This is not a legal opinion, ownership determination, or licence change. Repository visibility does not establish copyright ownership. A missing root LICENSE does not prove that no licence was granted elsewhere.

## 1. Method and limits

The initial pass inspected repository metadata and available root-level `README.md`, `LICENSE`/equivalent, `CONTRIBUTING.md`, and `AGENTS.md` files where accessible. It did not enumerate every file, commit, branch, asset, dependency, embedded work, or contributor.

Classifications below are:
- **Explicit licence:** a root licence file and/or README identifies a licence.
- **No root licence located:** the expected root files were not found in this pass; this is not proof that all content is unlicensed.
- **Project-specific restriction:** confidentiality, evaluation-only, publication, or governance restrictions are stated in project records.
- **Review required:** ownership, third-party material, contributor grants, or scope cannot be settled from root-level evidence.

## 2. Repository-level findings

| Repository | Visibility / role | Licence evidence from this pass | Initial stewardship assessment |
|---|---|---|---|
| `aztech` | Public; portfolio and historical publications | Root MIT; README says MIT | **High-priority conflict.** Existing MIT grant must be respected. New AZTech restrictive terms cannot retroactively narrow prior grants. Inventory files and versions before any new licence. |
| `astra-threat-modeling-framework` | Public; ASTRA methodology and templates | Root CC BY 4.0; README and CONTRIBUTING confirm attribution and compatibility | **Existing permissive grant.** Contributions are invited and PRs are said to be under CC BY 4.0. Preserve this grant; review contributor history and embedded spreadsheet/template assets before any prospective change. |
| `clankerese` | Private; experimental language and Rust implementation | Root Apache-2.0; README says Apache-2.0 | **Existing permissive grant.** The Apache grant includes broad copyright and patent permissions. Preserve existing grants; inspect Rust dependencies, generated files, and contribution history. |
| `ai-perspectives` | Private; research pilot | Root Apache-2.0 | **Existing permissive grant.** Also contains externally sourced material, quotations, AI outputs, and contributions governed by source-specific and project rules. Root licence must not be assumed to relicense third-party sources. |
| `ai-perspectives-public` | Public curated/published edition | Root Apache-2.0 | Same third-party-source and contribution caveat as the private research repository. Check whether public and private copies share exact files and whether any source-derived content is separately restricted. |
| `lore` | Private; canonical corpus and governance workbench | No root LICENSE located in this pass; README points to accepted project-specific licensing decision | **Strict project-specific path.** Existing LORE decision: Provisional Evaluation now; target Apache-2.0 for code/tooling + CC BY 4.0 for specs/docs at v1.0.0, gated on governance lock-in. Do not apply AZTech's general licence model. |
| `lore-draft` | Public; curated LORE draft | Root licence not confirmed in this pass; LORE records identify evaluation-only terms and a draft licence | **Strict LORE path.** Inspect exact current licence file, public/private content correspondence, and any release-specific notices. No AZTech re-licensing. |
| `lore-mcp-decomposition-demo` | Public; operational deployment demonstration | No root LICENSE located in this pass | **Review before broader reuse.** Contains deployment, network, authentication, and security configuration examples. Check third-party compose images, scripts, dependencies, secrets hygiene, and whether any upstream LORE content is copied or merely referenced. |
| `LORE-smoketest` | Private; minimal Git integration smoke-test fixture | No root LICENSE located in this pass | Keep isolated and private unless a clear need arises. Ensure no canonical corpus, private records, credentials, signing material, or real author-only records enter it. |
| `racp` | Private; protocol design draft | No root LICENSE located in this pass | **High-priority candidate for explicit project decision.** Draft status and contributor/independent-reader evidence matter. Do not assume the AZTech policy applies without an RACP-specific decision. |
| `raad` | Private; lightweight development-method draft | No root LICENSE located in this pass | Candidate for future public release after independent-reader testing and explicit licence decision. Draft source and any AI-originated text require authorship/provenance review. |
| `strata` | Private; working specification and implementation | No root LICENSE located in this pass | **Keep current publication gates.** Draft is not frozen; four publication tests remain the stated gate. Review implementation dependencies, prior-art excerpts, test corpora, outside handoffs, and contributor rights before release. |
| `traveller-corpus` | Private; canonical Traveller milieu corpus | No root LICENSE located in this pass | **Keep private and preserve author-private boundary.** `claude/Author-Private.md` is explicitly excluded from player/shared outputs. Review game publisher IP, third-party source quotations, commissioned assets, maps, and generated content before any curated public edition. |
| `traveller-solo-free-trader` | Private; personal solo campaign | No root LICENSE located in this pass | Keep private by default. Character/NPC records, purchased rules references, and third-party setting material need separate review before publication. |
| `angel-specs` | Private; Traveller Angel platform technical specifications | Not inspected in this pass due tool-call limits | Review later for third-party dependencies, technical secrets, and Traveller-derived content. Do not infer licence from adjacent repositories. |
| `traveller-purn` | Private; currently empty per AGENTS.md | No README or root licence located; AGENTS says no established project purpose or baseline | No substantive IP inventory possible. Do not infer intended content or create project structure. |
| `road-rocket` | Private; confidential vehicle design and business materials | No root LICENSE located in this pass; README explicitly says private/confidential | **Do not publish or relicense.** Investor teaser awaits securities-counsel review; reference renders internal; engineering data provisional. Preserve source confidentiality and third-party reference restrictions. |
| `kitsune-review-public` | Public; generated limited review package from private Road Rocket source | No root LICENSE located in this pass | **Publication boundary is narrow.** Only approved generated artifacts from private source are published. No private engineering history, unapproved reference imagery, or implication of validated engineering. Check generated asset provenance and any embedded third-party geometry/images. |
| `tmc-drive-threat-model-2025` | Public; historical hackathon submission | No root LICENSE located in this pass | Preserve team attribution and historical integrity. Distinguish original team work from later additions. Review co-author/team-member rights and any third-party diagrams, templates, or source material before selecting a licence. |

## 3. Findings that materially affect the AZTech policy

### 3.1 Existing grants cannot be silently replaced

At least four repositories in this pass have explicit permissive root licences:
- AZTech — MIT.
- ASTRA — CC BY 4.0.
- Clankerese — Apache-2.0.
- AI Perspectives (private and public editions) — Apache-2.0.

Those grants are not compatible with a blanket retrospective conversion to an entity-restricted licence. Any future change must be prospective and scoped to material for which the rights holder can grant the new terms. Existing valid permissions remain in force.

### 3.2 LORE is a deliberate exception

LORE has its own accepted licensing direction and a governance lock-in gate. The general AZTech framework must not be used to alter that direction. LORE's current canonical repository is private; its curated public draft is a distinct publication surface. The precise current public-draft licence text and scope still need a focused follow-up check.

### 3.3 Third-party content is a separate rights layer

A repository-level licence does not automatically cover:
- Third-party images, logos, diagrams, maps, fonts, datasets, and reference photography.
- Quotations or excerpts from books, standards, game books, websites, or other publications.
- Dependencies and generated assets with their own licences.
- Contributions from collaborators or team members who have not granted the necessary rights.
- AI-generated material whose copyright status or source provenance is uncertain.

These must be tracked at file or asset level where material.

### 3.4 Confidentiality and publication gates outrank convenience

Road Rocket's confidentiality boundary, Traveller corpus's author-private material boundary, STRATA's publication tests, LORE's governance gate, and Kitsune's generated-artifact-only publication boundary must remain intact. An umbrella licensing policy is not permission to publish.

## 4. Recommended inventory schema

For each repository and material asset, the follow-up audit should record:

| Field | Meaning |
|---|---|
| Repository / path | Exact location and default branch or revision |
| Work / asset identity | Human-readable description and stable identifier if available |
| Rights holder | Known owner; otherwise unknown or disputed |
| Author / contributors | Authorship and contribution evidence |
| Existing licence | Exact licence, version, file path, and applicable revision |
| Licence scope | Which files/work products the grant covers |
| Third-party material | Source, licence/permission, and restrictions |
| Dependencies | Package, version, licence, and notices |
| Confidentiality / publication status | Public, private, restricted, provisional, or unknown |
| Proposed future route | Retain existing grant, prospective new licence, separate agreement, permission required, or exclude |
| Evidence | Source files, commit, PR, agreement, or correspondence |
| Confidence / open issue | Confirmed, inferred, unknown, or needs legal review |

## 5. Priority follow-up

1. **AZTech:** determine exactly what the root MIT grant covers and whether the 1995 article and future stewardship documents are separate works or covered documentation.
2. **ASTRA:** inventory contributor PRs, spreadsheets, embedded examples, diagrams, and third-party references under CC BY 4.0.
3. **Clankerese:** inventory Rust dependencies, copied snippets, generated code, and contributor grants under Apache-2.0.
4. **AI Perspectives:** separate original analysis/tooling from third-party source material, quotations, and contributor submissions; confirm the same for the public edition.
5. **LORE:** independently verify the exact public-draft licence and maintain its separate governance path.
6. **Public technical projects without a root licence:** RACP, RAAD, STRATA, TMC-Drive, and the MCP demo need explicit project-specific licensing decisions before broad reuse is encouraged.
7. **Restricted/private projects:** Road Rocket, Traveller corpus, solo campaign, and Angel specs require rights and publication review before any public release.
8. **Kitsune public package:** map each generated artifact to the private source revision and upstream asset provenance.

## 6. Limitations

This is a repository-root survey, not a complete rights audit. Some repositories could not be inspected in this pass due connector/tool-call limits. No git history, PR authorship, binary metadata, dependency manifests, file-level notices, external permissions, contracts, or copyright registrations were examined. No legal conclusion is made about ownership, work-for-hire, joint authorship, fair use, or the scope of any licence.

No repository licence was changed. No content was made public. No trust or rights transfer was created.
