# Content contract

| Location | Purpose |
|---|---|
| booklets/<CODE>/inputs | Original owner-supplied files, unchanged |
| booklets/<CODE>/planning | Plan, allocation, source mapping and progress |
| booklets/<CODE>/drafts | Versioned unit drafts / candidate markdown |
| booklets/<CODE>/research | Source register, evidence, reference notes |
| booklets/<CODE>/quality | Actual gate reports and review evidence |
| booklets/<CODE>/output | Approved deliverables or explicitly labeled candidates |
| knowledge-base/inbox | Original uploaded authorized shared sources |
| knowledge-base/regulations | Catalog/category for laws and regulations |
| knowledge-base/standards | Catalog/category for standards |
| knowledge-base/procedures | Catalog/category for procedures |
| knowledge-base/technical-references | Catalog/category for technical references |
| knowledge-base/general | Catalog/category for other sources |
| templates | Common authorized template/forms; active software pack remains authoritative |

Map this archive layout into the actual local Harness layout; keep the local project.json, plan/allocation and actual CLI states authoritative for runtime. Do not assume direct folder equivalence or replace Harness with this archive. Record origin commit and SHA-256 where available. Preserve original sources in inbox; use catalog records rather than silently moving or duplicating files. Validate source identity and edition, relevance, access permission, publication rights, OCR/extraction quality and applicable limits before use. Store document claims with evidence; no fabricated approvals.

Binary-read acceptance: use an explicitly supported and authorized retrieval method; verify exact document contents, structure and source identity. If unavailable, report not verified and do not bypass a blocked action. No automatic workflow or remote execution is installed by this scaffold.

## Mandatory GitHub delivery — owner directive (2026-12-15)
For every subsequent booklet delivery, store the actual editable Word (.docx) binary in this private repository under `booklets/<CODE>/output/` with a distinct versioned filename and explicit review/candidate/final status. A chat download link, receipt, hash, or manifest alone does not satisfy delivery. Before reporting GitHub delivery complete, verify the committed file exists on main (or the explicitly agreed delivery branch), read it back using a supported authorized method, and compare SHA-256 to the generated original. Record exact path, commit SHA, file SHA-256, measured page count and QA/release status; provide a direct GitHub file link to the owner. Preserve previous versions. This authorizes private archival of the generated booklet deliverable only, not public release, human approval, or transfer of restricted source documents. If binary upload or readback cannot be completed via a supported authorized route, explicitly report the blocker and mark GitHub delivery pending; do not simulate success or bypass a blocked operation. A chat attachment may supplement, but not replace, the repository copy. Recovery archives may also be stored when authorized and screened for restricted material; this is not a substitute for the Word file.


## Mandatory collection Master Template — DN-COMPETENCY-MASTER v1.0.1 (2026-12-15)
The single canonical contract is in the software repository: [MASTER-TEMPLATE.md](https://github.com/mjmadani07-dotcom/DocNova/blob/main/docs/MASTER-TEMPLATE.md) and [MASTER-TEMPLATE-v1.0.1.json](https://github.com/mjmadani07-dotcom/DocNova/blob/main/docs/MASTER-TEMPLATE-v1.0.1.json), corrected at commit d9fd5e2681f90bb185eb4553824634804a06384f. Read both before authoring or revising any booklet; resolve and pin actual version/commit/hash. No per-booklet redesign; identity must be text with bold labels, never a table. Apply MT0–MT3 and store evidence under booklets/<CODE>/quality/MASTER-TEMPLATE-CONFORMANCE.json. Keep native Harness pack and Quality Gates authoritative for scientific/production acceptance; record conflicts and block affected stages. Do not treat this pointer as binary template storage, automatic enforcement, or evidence previous outputs conform. Preserve original inputs and earlier outputs.


Master v1.0.1 restores original B Lotus and Times New Roman, 13/11 pt body, 1.20 line spacing, 6 pt after, 0.6 cm first line, 2.5 cm simplex margins. v1.0.0 superseded; preview fonts must not become collection defaults. Final conformance requires target-font render verification.


## Mandatory KB0 and KB1 — Iranian refinery context, 2026-12-15
Read [canonical KB gate](https://github.com/mjmadani07-dotcom/DocNova/blob/main/docs/KNOWLEDGE-BASE-GATE.md). Standards-only independent analysis → KB0 actual authorized content review → PD0 independent public web research → draft audit → native authoring → KB1 context application review before acceptance/delivery. The predominantly South Pars procedures supply realistic Iranian refinery context, not universal legal or corporate requirements. Reconcile all catalog records and inbox inventory; read relevant actual content; record scope, permission, locator, generalized finding, per-unit application and exclusions. Missing or materially inadequate evidence blocks progress; no silent omission. Use templates/KB0-CONTEXT.example.json, templates/KB1-CONTEXT-REVIEW.example.json, templates/KB-GATE-EXPECTED.example.json. Populate planning/KB0-CONTEXT.json, planning/INDUSTRIAL-CONTEXT.md, quality/KB1-CONTEXT-REVIEW.json and bind actual evidence to native source disposition and research plan. Never send confidential text/identifiers to public web. Do not reproduce restricted forms or assume SPGC-specific thresholds and workflows apply elsewhere. Standalone structural validator in software repo tools/validate-kb-gate.mjs; no native automatic enforcement claimed. Old outputs require a new context audit, never retroactive PASS.
