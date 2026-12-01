# Sample Cases — Reviewer Examples

Three anonymised fact patterns. All party names are placeholders.

## Example 1 — cit-appeals-form-35

> *"Use the connector to draft a cit appeals form 35 (Form 35 CIT(A) appeal under Section 246A IT Act). Use anonymised placeholders for party names and figures."*

Tool sequence: get_agent_instructions() → list_case_types → create_case_folder("cit-appeals-form-35") → save_artifact (inputs/ + case-config.md) / read_case_folder → get_case_type_format("cit-appeals-form-35") → get_pleading_base → Reader (save_artifact case-facts.md) → Format (save_artifact format-shell.md) → Drafter (save_artifact draft-v1.md + save_draft_as_docx draft-v1.docx) → Verifier (save_artifact verification-report.md) → Refiner (save_artifact draft-v2.md + save_draft_as_docx draft-v2.docx) → Overseer (save_artifact opposing-notes.md + save_artifact final-draft.md + save_draft_as_docx final-draft.docx)

## Example 2 — itat-appeal-form-36

> *"Use the connector to draft a itat appeal form 36 (Form 36 ITAT appeal under Section 253 IT Act). Use anonymised placeholders for party names and figures."*

Tool sequence: get_agent_instructions() → list_case_types → create_case_folder("itat-appeal-form-36") → save_artifact (inputs/ + case-config.md) / read_case_folder → get_case_type_format("itat-appeal-form-36") → get_pleading_base → Reader (save_artifact case-facts.md) → Format (save_artifact format-shell.md) → Drafter (save_artifact draft-v1.md + save_draft_as_docx draft-v1.docx) → Verifier (save_artifact verification-report.md) → Refiner (save_artifact draft-v2.md + save_draft_as_docx draft-v2.docx) → Overseer (save_artifact opposing-notes.md + save_artifact final-draft.md + save_draft_as_docx final-draft.docx)

## Example 3 — high-court-appeal-section-260a

> *"Use the connector to draft a high court appeal section 260a (HC tax appeal under Section 260A IT Act on substantial question of law). Use anonymised placeholders for party names and figures."*

Tool sequence: get_agent_instructions() → list_case_types → create_case_folder("high-court-appeal-section-260a") → save_artifact (inputs/ + case-config.md) / read_case_folder → get_case_type_format("high-court-appeal-section-260a") → get_pleading_base → Reader (save_artifact case-facts.md) → Format (save_artifact format-shell.md) → Drafter (save_artifact draft-v1.md + save_draft_as_docx draft-v1.docx) → Verifier (save_artifact verification-report.md) → Refiner (save_artifact draft-v2.md + save_draft_as_docx draft-v2.docx) → Overseer (save_artifact opposing-notes.md + save_artifact final-draft.md + save_draft_as_docx final-draft.docx)

## Notes for the reviewer

- All examples use placeholders.
- No external API keys / accounts required.
- `save_draft_as_docx` requires `pandoc`.
- No automatic pseudonymisation runs: loaded documents are sent to the AI model you use (Claude or Gemini), so mask or replace client identifiers manually (or via the separate `pseudonymisation-gateway` repository as an optional manual step) when confidentiality requires it.

---

## Synthetic case folder for Anthropic reviewer

A fully-fictional, pre-masked case folder is bundled at:

`SAMPLE-CASES/synthetic-form-35-cit-appeals-section-14A/`

It contains 3 source documents (.docx) plus a `case-facts-background.md` narrative.

**To exercise the pipeline end-to-end**, point `read_case_folder(path)` at this folder and follow the orchestration script returned by `get_agent_instructions()`. The Reader stage will extract facts, the Format stage will load the case-type SKILL.md template, and the remaining four agents (Drafter → Verifier → Refiner → Overseer) will produce `final-draft.docx`.

All identifiers in the bundled documents are structural placeholders (`[Assessee-A]`, `[Registered-Office-Address-Placeholder]`, `[PAN-PLACEHOLDER-10-CHAR]`, `[DIN-PLACEHOLDER-19-DIGIT]`, `[Demand-Amount-Placeholder]`, etc.). `[Placeholder]` labels are a drafting aid, NOT a privacy control, and there is no automatic pseudonymisation or local-only re-substitution pass — loaded documents are sent directly to the AI model. Reviewers may replace placeholders with their own fictional values before invoking the pipeline if desired.

