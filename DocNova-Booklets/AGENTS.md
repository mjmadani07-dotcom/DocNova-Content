# DocNova-Booklets — independent final booklet workflow

Scope: this directory and its descendants. The user has deliberately replaced the legacy harness for this workflow. Do not execute or extend the harness for tasks in this directory.

- Read README.md and STATUS.json to resolve the requested booklet and the current Master Prompt. The active prompt is DocNova-Master-Prompt-v2.5.md.
- For a new booklet, read the complete four standard DOCX files in CODE/inputs/. The author's original is the primary content base, the reviewed edition is the format and supplementary research base, and the competency and assessment standards govern scope.
- Produce one coherent, learner-ready Word booklet following the active Master Prompt. Do not include production commentary, audit notes, or editorial analysis in the learner document.
- For an existing booklet, resolve the latest reviewed file via STATUS.json. When asked for limited corrections, preserve unaffected content and structure.
- Save each output under CODE/output/CODE-Final-vNN.docx with a new version number. Preserve all inputs and previous outputs byte-for-byte. Update STATUS.json and SOURCE-MANIFEST.json for each new output; record the SHA-256 and its actual review status.
- Keep legacy booklets/, knowledge-base/, and harness files unchanged. Do not assume SPGC is connected or that a file was transferred there. Record a historical receipt match only when verified.
- Before updating the remote repository, verify the exact committed files and the current remote head. The user approved publication of the current mirror in the existing public repository; do not infer approval for unrelated internal documents.

- Follow the mandatory collection identity template and canonical code/title registry in Master Prompt 2.5. The canonical code D3T2 supersedes historical D3T3; resolve the old code to D3T2 for active work. D3T3/ is a preserved historical archive, not another active booklet. Do not modify archived source bytes or silently change any approved title or code. For identity-only revisions, preserve scientific content and educational structure exactly.
