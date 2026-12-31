# Licensing Architecture and Open Decisions

**Status:** Proposed design record — not an accepted licensing decision or legal instrument.

## 1. Naming
The proposed umbrella name is **AZTech Stewardship Framework**. It describes the policy and governance collection, not a licence.

| Instrument | Intended purpose | Status |
|---|---|---|
| AZTech Individual & Community Use Licence (AICUL) | No-cost permission for eligible individual and community use | Working name |
| AZTech Institutional Use Agreement | Separate terms for corporate and government use | Working name |
| AZTech Contribution Agreement | Contributor permissions and rights needed to maintain and license combined works | Working name |
| AZTech Stewardship and Succession Charter | Future trust or successor-body governance | Working name |

“Interim” or “draft” should describe current status, not necessarily be embedded in the permanent instrument name.

## 2. Intended model
- Eligible individuals and community users: no-cost permission under the applicable licence.
- Corporate and government users: separate institutional permission on fair, proportionate terms.
- Institutional pricing: pay-what-you-want or nominal/token contribution as the normal starting point, with negotiated terms where resources, scale, or value received justify it.
- Copyright and trademark ownership: retained unless transferred by express legal instrument.
- Future stewardship: rights may be transferred or delegated to a constituted trust or successor body after governance and succession are established.

This model should not be described as OSI-approved open source if its licence restricts use by entity type.

## 3. Distinct rights
Implementation must distinguish copyright permissions; patent permissions, if any; trademark and project-identity permissions; contributor grants and rights to sublicense; conformance and canonical-publication authority; and trust ownership and governance authority.

A copyright licence does not itself transfer trademarks, establish a trust, authorize certification, or make a derivative canonical.

## 4. Existing AZTech repository licence conflict
The AZTech repository currently contains a root MIT LICENSE, and its README states that the repository is MIT-licensed. The MIT text grants broad permission to use, copy, modify, distribute, sublicense, and sell covered software and documentation, subject to its conditions.

That grant must be respected. A newly written policy cannot retroactively withdraw permissions already granted. It is unsafe to describe AICUL as already governing the existing AZTech repository or all of its contents.

Before an operative AZTech licence is issued:
- Identify works covered by the existing MIT grant.
- Establish ownership and third-party rights for intended works.
- Decide whether future versions or newly created works can be separately licensed.
- Decide whether the root MIT licence should remain, or whether future releases can be scoped differently after legal review.
- Do not represent a change as revoking previously granted rights.
- Document the effective scope and date of any new licence.

## 5. LORE boundary
LORE is not to be migrated to this general AZTech model. Its current accepted decision specifies Provisional Evaluation licensing until v1.0.0, then a target of Apache-2.0 for code/tooling and CC BY 4.0 for specifications/documentation. The v1.0.0 transition is gated on governance lock-in.

The LORE governance action requires a governance model, named participants and succession, a functioning organization, and assigned rights and responsibilities. Its anti-capture controls include trademark/name policy, conformance governance, specification versioning, and stewardship/succession.

This record does not amend or reinterpret LORE's accepted decision.

## 6. Open legal and policy questions
Resolve nonprofit and educational eligibility; employee personal use versus employer-directed activity; contractor and consultant use; rights to use, copy, modify, redistribute, sublicense, and publish derivatives; reciprocal conditions; patents and third-party dependencies; contributor grants and future relicensing; institutional fee discretion and waivers; governing law and liability; and how a future trust receives rights without disrupting existing licences.

## 7. Status and authority
This document is a proposal. It does not grant rights, impose obligations, establish a trust, or supersede an accepted project decision. Adoption and legal instruments require explicit owner action and appropriate legal review.

## 8. Owner's temporal boundary decision — 2026-12-30

The owner has set the intended end of the legacy MIT distribution window at **2027-12-30 inclusive**, with a clean UTC cutover at **2027-12-31 00:00:00 Z**. The intended start is the applicable repository/work creation date.

This is a distribution-policy boundary, not an expiration date for MIT grants already received. Existing recipients' valid MIT permissions are not automatically terminated or narrowed by a later change in what the owner distributes. The exact creation-date anchor, covered works/versions, and treatment of continuing Git access, clones, forks, caches, mirrors, and subsequent commits must be resolved in the implementation plan. The current root MIT LICENSE and README must remain accurate and must not imply retroactive expiry. Any post-cutover licence must be prospective, separately identified, and limited to rights the owner can grant.

This records the owner's policy decision; it is not an operative amendment to MIT or a legal conclusion about the grant's scope.
