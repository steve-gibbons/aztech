# AZTech File-Level IP and Licence Scope Audit

**Repository:** `steve-gibbons/aztech`  
**Branch:** `main`  
**Audited tree:** `257e24dae807952f3a9f74651f26f027bbda3bb9edf32c490dc6ba118e91ae71`  
**Audit status:** Read-only evidence review; not a legal opinion or definitive licence-scope determination. The audited 17-file tree predates this audit report; the report itself is the eighteenth tracked file in the current tree.

## 1. Executive finding

The repository is public and currently has a root MIT licence. The root README expressly says the repository is MIT-licensed. The README's MIT statement was present in the repository's initialization commit (`934cc5b9b2423b24e0613a0c5fbf1124fb07e60a2a9b8e565afd9baa01ea23bc`); the root `LICENSE` was added in a subsequent commit (`9045a1ef467df24cb68c6087e9e141cfd83105b20d94f53cd6ee7291a4c63de7`). The current README continues to point to that licence.

The safest operational assumption is therefore that the repository has been presented to the public as MIT-licensed, and that any file intended to be excluded needs clear, contemporaneous, rights-supported evidence. This audit does not conclude that every individual file is legally covered by MIT: the licence's defined term is “Software and associated documentation files,” and the repository's exact intended scope, rights ownership, and third-party exceptions require legal interpretation.

**Do not replace, narrow, or remove the root MIT licence as a way to implement the proposed AZTech entity-restricted model.** Preserve existing grants. Any new arrangement must be prospective, explicit about its covered works and versions, and supported by the rights holder(s).

## 2. Repository baseline and evidence

- GitHub repository metadata: public; default branch `main`; not archived.
- Recursive tree query was not truncated. It lists 17 tracked files and no binary assets.
- No `AGENTS.md` is present in the audited tree.
- Root `README.md` states: “MIT. See [LICENSE](LICENSE).”
- Root `LICENSE` is the standard MIT text with the notice `Copyright (c) 2026 AZTech`.
- The MIT licence was added as a standalone commit on 2026-12-29. The earlier initialization commit already contained the README's MIT statement.
- No dependency manifest, package lock, vendored dependency directory, image, font, PDF, or other binary asset is present in the audited tree.
- This pass did not inspect GitHub Pages deployment configuration, external hosting copies, historical branches, forks, or every commit's full file history.

## 3. File-by-file inventory

| Path | Observed role/content | Licence and rights assessment | Audit disposition |
|---|---|---|---|
| `LICENSE` | Root MIT text; copyright notice names AZTech | Express grant for “Software and associated documentation files”; the notice does not independently prove AZTech is the legal owner of every work. | **Existing grant — preserve.** Ownership/authority behind the notice needs confirmation. |
| `README.md` | Repository description and explicit MIT declaration | Its initial version included the MIT statement before the standalone licence file was added. It reinforces repository-level MIT presentation. | **High-confidence repository-level evidence.** |
| `index.html` | Public portfolio page; professional profile, project descriptions, links, interests, and historical publication card | Added before the standalone MIT file; README already described the repository as MIT. Contains original prose and links to third-party sites/repositories. Linked destinations are not thereby relicensed. | **Likely within repository MIT presentation;** review third-party names/marks and accuracy separately. |
| `styles.css` | Original site styling and responsive/print rules | Added before the standalone MIT file; no external assets or imports observed. | **Likely within repository MIT presentation.** |
| `resume.html` | Public web résumé and professional history | Added before the standalone MIT file; includes original résumé prose and factual claims. Underlying career facts are not owned as such, but the authored selection/wording may be protected. | **Likely within repository MIT presentation;** verify source and accuracy independently. |
| `WORK-BRIEF-PORTFOLIO.md` | Portfolio scope, content safeguards, and participation declaration | Added after the root MIT file; repository README continues to identify the whole repository as MIT. No separate rights notice. | **Potentially within repository MIT presentation;** no separate exclusion is evidenced. |
| `WORK-RESULT-PORTFOLIO.md` | Portfolio implementation result, publication safeguards, checks, and limitations | Added after the root MIT file; no separate rights notice. | **Potentially within repository MIT presentation;** no separate exclusion is evidenced. |
| `publications/security-policy-and-procedure-1995.md` | Normalized text edition of the 1995 article, with archival note and later author retrospective | Added after the root MIT file. The file is presented as an article by Steve Gibbons, published in *Digital Systems Journal* in Nov/Dec 1995, pp. 8–10. The publisher's cessation does not establish that copyright reverted or was never assigned. The original publication agreement, copyright notice, and any assignment/licence are not in this repository. | **Rights chain unresolved; high priority.** Do not assume either that AZTech owns all rights or that the article is excluded from the repository's MIT representation. |
| `WORK-BRIEF-1995-ARTICLE.md` | Records source scan, redaction, publication metadata, and archival scope | Added after the root MIT file. It describes a supplied scan as the source; the scan itself is not in the current tree. | **Potentially within repository MIT presentation.** Source-scan rights and provenance are not documented here. |
| `WORK-RESULT-1995-ARTICLE.md` | Records transcription, redaction, publication card, checks, and limitations | Added after the root MIT file. It says the original scan and redacted PDF were not committed. | **Potentially within repository MIT presentation.** The result record is not evidence of ownership of the underlying article or scan. |
| `stewardship/README.md` | Index and status notice for proposed stewardship materials | Added after the root MIT file. Explicitly says the documents are proposals and not operative instruments, and acknowledges the existing MIT grant. | **Proposal, not licence.** Current repository presentation may still expose it to the root MIT scope; no separate licence notice. |
| `stewardship/INTERIM-INTELLECTUAL-PROPERTY-POLICY.md` | Proposed ownership, access, institutional licensing, contribution, and governance policy | Added after the root MIT file. Explicitly not adopted and not an operative licence. It cannot itself alter rights in other files. | **Proposal, not operative policy.** Root MIT scope remains a question. |
| `stewardship/LICENSING-ARCHITECTURE.md` | Proposed licence family and unresolved design decisions | Added after the root MIT file. Explicitly not an accepted decision or legal instrument. | **Proposal, not operative licence.** Root MIT scope remains a question. |
| `stewardship/LORE-ALIGNMENT.md` | Records boundary preserving LORE's independent licensing decisions | Added after the root MIT file. It is an AZTech explanatory record, not a LORE licence grant. | **Proposal/boundary record.** It does not change LORE rights or decisions. |
| `stewardship/WORK-BRIEF.md` | Scope and boundaries for the stewardship drafting task | Added after the root MIT file. | **Project record;** no separate rights notice. |
| `stewardship/WORK-RESULT.md` | Records proposal deliverables, checks, and limitations | Added after the root MIT file. | **Project record;** no separate rights notice. |
| `stewardship/REPOSITORY-IP-LICENCE-INVENTORY.md` | Initial survey of 19 repositories and licensing risks | Added after the root MIT file. It includes factual repository descriptions and original analysis. | **Project record;** no separate rights notice. |

**Tree-count correction:** the current tree contains 16 file paths, not 12. The 12-file count in the baseline bullet above is superseded by the complete table: 4 root files, 3 publication/work-record files, and 7 stewardship files. No binary assets were listed.

## 4. Key scope issues

### 4.1 Repository-wide representation

The README's MIT declaration predates the standalone licence file and the later additions. It is not safe to infer that only files existing on the date the LICENSE file was added are covered. Conversely, the MIT text does not automatically grant rights in third-party material or works the licensor did not own or have authority to license.

The root notice and README together create a strong public representation that the repository is MIT-licensed. The exact legal reach to each later work, including the 1995 article and stewardship documents, is not resolved by this technical audit.

### 4.2 The 1995 article

Evidence in the repository establishes the article's title, author attribution, publication name, issue, and page range as recorded by the current archive. It does not establish the publishing contract, copyright notice printed in the original issue, any rights assignment, or the legal effect of the publisher ceasing operations.

Before assigning a distinct licence to the article, locate and review the original scan (including its copyright line and publisher terms) and any publication correspondence/agreement. The text edition and retrospective are also later editorial contributions; distinguish those from the original article in any future rights schedule.

### 4.3 Copyright notice names AZTech

The MIT notice says “Copyright (c) 2026 AZTech.” The proposed policy identifies Stephen Patrick Gibbons as policy owner and says rights remain with the author or applicable rights holder. The repository does not contain an assignment, entity formation record, or other evidence establishing AZTech as a separate legal rights holder or establishing which person/entity owns each file.

Confirm whether “AZTech” is a trade name/brand used by the author or a separate legal entity, and confirm the rights holder for each work. Do not treat the notice as conclusive evidence of title.

### 4.4 Third-party and linked material

The tracked tree contains no bundled binary assets or dependency manifests. It does contain links to external projects, publications, and services and references third-party brands/organizations. A link does not grant a right to copy the destination content. Any future embedded logo, screenshot, font, photograph, quotation, or other asset needs its own provenance and licence/permission record.

### 4.5 Proposed stewardship documents

The stewardship documents consistently disclaim adoption and operative effect. They are not a licence, copyright assignment, trust instrument, or institutional offer. However, they were added to a repository whose README states MIT. Their inclusion does not, by itself, establish a carve-out from the root repository licence. If the owner intends those policy texts to be separately controlled, that scope needs an explicit, legally reviewed notice and a repository structure/metadata strategy that does not misrepresent existing grants.

## 5. Recommended next steps

1. **Confirm rights holder and meaning of “AZTech”** in the root copyright notice, including whether it is a trade name or legal entity.
2. **Recover the original 1995 publication scan and publication agreement/terms**, and inspect the copyright line. Record the distinction between original article, normalized transcription, archival note, and retrospective.
3. **Obtain legal review of the root MIT grant's scope**, including later additions and the effect of the README's initial MIT statement. Do not attempt to withdraw previously granted rights.
4. **Choose a prospective licensing boundary** for genuinely new works and versions, with explicit file/path/version identifiers, notices, and ownership evidence. Consider a separate repository for future restricted works if that is the clearest way to avoid confusing the public MIT representation.
5. **Maintain a per-file rights manifest** for future assets, contributions, third-party material, and versions. A root licence should not imply broader rights than the owner actually holds.
6. **Keep AICUL and the Institutional Use Agreement as draft names only** until eligibility, permissions, sublicensing, derivatives, attribution, employee/contractor activity, waivers, liability, and governing law are settled and instruments are reviewed by counsel.
7. **Do not change the root LICENSE or README licence statement as part of this audit.**

## 6. Checks and limitations

### Checks performed
- Re-read live repository metadata and the recursive `main` tree.
- Confirmed the tree response was not truncated.
- Fetched the current root README and LICENSE, the article text and its work records, all stewardship documents, portfolio pages, and stylesheet.
- Inspected the commit that introduced the README's MIT statement and the separate commit that added the root MIT file.
- Confirmed the current `LICENSE` blob SHA is `bbbd1e2f837cda5d45cefa7b2b1dd40c4afa2ad13334ae7117f2082aaf8e5a02`, and the audited tree SHA is recorded above.
- No repository file was modified during the inspection phase.

### Not performed
- No legal opinion, contract review, copyright registration search, ownership investigation, or publisher-rights investigation.
- No complete historical branch/fork/clone survey.
- No external asset permission review or link-destination licence review.
- No binary asset or dependency audit beyond the current tree listing (none were present in the tree).
- No website rendering, accessibility, or automated test run.

This document is an evidence inventory and risk analysis, not a legal opinion, ownership determination, or operative licence. Unknown rights remain unknown; they are not presumed to belong to AZTech or to the author.


## 7. Additional evidence located after the initial audit

### 7.1 Original issue scan

A three-page scan of the article was located in the current conversation files as `Adobe Scan Jan 6, 2025.pdf` and visually inspected page by page. It is not part of the AZTech repository tree.

The scan confirms:
- Article title: “Security Policy And Procedure.”
- Byline: Steve Gibbons.
- Publication: *Digital Systems Journal*, November/December 1995.
- Printed pagination: 8–10.
- The page 10 author biography identifies Steve Gibbons as founder and president of AZTech Software, Consultants, and Services, Phoenix, and includes historical AZTech contact details.
- No copyright notice or article-specific rights statement was visible on the three scanned article pages.

The absence of a notice on these pages is not proof that no copyright existed, that no contributor agreement applied, or that no rights were assigned or licensed. The scan does not include a cover, masthead, contributor guidelines, subscription terms, or the publisher's contract. It should be preserved as source evidence but not automatically committed or redistributed as a facsimile without deciding its reproduction rights and redacting obsolete contact details where appropriate.

### 7.2 Publisher and serial-publication records

Publicly indexed records add useful context but do not resolve the article's rights chain:

- A public dataset record for *Digital Systems Journal* volume 17, issue 6 (November/December 1995) identifies Cardinal Business Media, Inc. as author/claimant for the serial registration and lists the issue's publication date as 1995-12-01 and registration date as 1995-12-11. See https://www.uspto.report/copyright/registration/CSN0100674951.
- A separate public dataset record describes the serial as beginning in 1992 and identifies Cardinal Business Media, Inc. as publisher/claimant. See https://www.uspto.report/copyright/uncategorized/CSN0100674.
- A trademark-history aggregation reports Professional Press, Inc. as the original applicant for the *Digital Systems Journal* mark and Cardinal Business Media, Inc. as a later owner before publication. The mark was later cancelled in 2001. This is a trademark-history lead, not evidence of the transfer of article copyrights. See https://furm.com/trademarks/digital-systems-journal-74290405.
- A 1995 industry directory/search result describes the journal as a Computer Economics title, but this secondary bibliographic entry does not establish copyright ownership or a corporate succession chain. See https://assets.cengage.com/gale/tlist/sb5101.pdf#page=72.

These records indicate that Cardinal Business Media was associated with the serial and its registration in the relevant period. They do **not** establish that Cardinal owned the copyright in Steve Gibbons's individual article, that it acquired the article's copyright from Professional Press, or that any rights reverted when the publisher ceased operations. The Copyright Office dataset mirrors expressly disclaim being a substitute for official records and should not be used alone for legal conclusions.

### 7.3 AZTech historical identity

The scanned author biography itself identifies AZTech Software, Consultants, and Services as the author's business. An independently indexed 1995 anonymous FTP site list also describes AZTech Software Consultants and Services in Tucson and identifies Steve Gibbons as the administrator/contact. See https://groups.google.com/g/comp.archives.admin/c/QlsbF2m6uNY.

This supports treating “AZTech” as a historical business/trade identity used by the author, but does not establish its current legal form, current ownership, registration status, or whether any separate entity owns the 2026 repository contents. The root MIT copyright notice still requires clarification.

## 8. Revised next steps

1. Locate any surviving contributor agreement, assignment, permission request, email, invoice, or correspondence with *Digital Systems Journal*, Professional Press, or Cardinal Business Media. Search personal archives and backups if available.
2. If no agreement survives, ask a copyright attorney to assess the default statutory position and the evidence from the actual issue, including the publisher's serial registration. Do not infer rights reversion from publisher closure.
3. Determine the legal status of the historical AZTech business and whether the 2026 “AZTech” notice is intended as a trade name notice or identifies a separate legal entity.
4. Keep the scan as a restricted source artifact pending rights review; the current normalized text edition and any future facsimile should have separate provenance and rights entries.
5. Continue to preserve the root MIT licence and do not issue a restrictive licence for the article or stewardship material until the rights and scope questions are resolved.


## 9. Owner-provided clarification (2026-12-30)

The author has now stated that:

- The publisher granted him author rights to publish the article on his own website.
- AZTech Software, Consultants, and Services was operated as a sole proprietorship/DBA, not as a separate incorporated legal entity.

These are owner-provided facts recorded from the author's statement; no underlying permission, agreement, correspondence, or business-registration record has been inspected.

### Effect on the assessment

1. The website-publication permission is meaningful evidence that the author was authorized to republish the article on his own website. It does **not**, without the permission's wording and context, establish that the author retained or reacquired every copyright right, that the permission was exclusive or transferable, or that he may now sublicense the article under MIT or a new AZTech licence.
2. The AZTech name should be treated provisionally as the author's sole-proprietor trade name/DBA, rather than as a separate corporate rights holder. The user's statement does not independently establish the DBA's jurisdiction, registration, dates, or exact registered form.
3. The 2026 notice `Copyright (c) 2026 AZTech` therefore appears to refer to the trade name used by the author, not a separate incorporated entity. For future notices, identify the actual natural-person rights holder or use an accurately qualified trade-name form after confirming the applicable jurisdictional details. Do not silently rewrite the existing notice as part of this audit.
4. The article's rights chain is narrowed but not fully resolved. The key remaining question is the scope and conditions of the publisher's author-publication permission and whether any separate agreement assigned or licensed additional rights.

### Revised next steps

1. Search for the publisher's permission in email, correspondence, archived website files, backups, or other personal records. A copy, date, sender, and exact wording would materially improve the assessment.
2. If the permission cannot be located, record the author's recollection as the available evidence and obtain legal advice before treating the article as eligible for a new licence or broader redistribution.
3. Confirm the historical DBA jurisdiction and exact trade-name styling if the owner wants the copyright notice or future licence notices to name AZTech.
4. Continue to preserve the existing root MIT licence and README representation pending legal review. Do not infer that the publisher's limited website-publication permission authorized a later MIT grant of the article.
5. Keep the article, the author's later retrospective, the normalized transcription, and the scan as distinct rights/provenance entries.


## 10. Bounded audit closeout (2026-12-30)

**Disposition: Closed as an evidence and risk inventory; legal/licensing implementation deferred.**

The owner-provided clarification resolves the practical identity question for this work: AZTech was operated as a sole proprietorship/DBA, not a separate incorporated entity. The audit therefore treats AZTech as the author's historical trade name, subject to the stated evidentiary limitation that no DBA registration record was inspected.

The author's recollection that the publisher granted website-publication rights is recorded as evidence of permission for that stated purpose. The exact grant and any wider rights remain unverified. This audit does not need to remain open to preserve that uncertainty.

The following are now closed for this bounded task:
- Repository and current-file evidence inventory.
- Identification of the root MIT licence and README representation as constraints that must be preserved.
- Initial survey of the 19 repositories and identification of explicit licences and project-specific publication boundaries.
- Identification of the 1995 article's available source evidence and the distinction between website-publication permission and broader sublicensing authority.
- Recording of the owner's AZTech sole-proprietorship/DBA clarification.
- Preservation of LORE's independent licensing decision and governance gate.

The following are explicitly **parked, not silently resolved**:
- Legal interpretation of the existing AZTech MIT grant and its scope over later-added files.
- Whether the article's publisher permission or any other agreement permits broader redistribution or relicensing.
- Exact historical DBA registration details and the preferred legal form of future copyright notices.
- Final eligibility rules, derivative/redistribution rights, contributor permissions, institutional fee/waiver authority, governing law, and liability terms.
- Formation and succession arrangements for any future stewardship body.
- File-level rights audits of the other repositories and third-party materials.

No additional evidence is available in this work session that would responsibly resolve those parked items. Do not block unrelated project work on them. Reopen this audit only if new documentary evidence appears, a legal review is commissioned, or the owner decides to adopt an operative licensing instrument.


## 11. Owner's temporal boundary decision (2026-12-30)

The owner has stated the following intended cutover rule for AZTech material currently presented under the repository's MIT grant:

- The intended MIT distribution window begins on the applicable repository/work creation date.
- MIT-labelled downloads/distributions made through **2027-12-30 inclusive** are intended to remain under the MIT terms presented at the time of distribution.
- The intended clean cutover is **2027-12-31 00:00:00 UTC (midnight Zulu)**. Distributions beginning at or after that instant are not intended to be newly offered under the legacy MIT arrangement; they must be governed by a separately identified prospective licence or distribution boundary, if the owner has rights to do so.

**Critical legal distinction:** this is recorded as the owner's distribution/cutover policy decision, not as a finding that MIT permissions granted before the cutoff expire at the cutoff. A recipient who received a valid MIT grant before the cutoff generally retains that grant according to its terms; changing the repository's future distribution policy does not automatically terminate or narrow previously granted permissions. The cutoff therefore controls the owner's future offers/distributions, not the duration of recipients' existing grants.

The exact creation-date anchor and the work/file scope must be identified in any implementation schedule. The repository's existing root LICENSE and README must not be edited to imply that prior MIT grants expire. Before implementation, legal review should confirm the treatment of ongoing public Git access, clones, forks, cached archives, package mirrors, releases, and later commits to existing branches. A new licence can govern only works/versions for which the owner has the necessary rights and can clearly identify the prospective scope.

This decision closes the owner's policy preference for the temporal boundary. It does not itself amend the existing MIT licence or create an operative replacement licence.
