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
