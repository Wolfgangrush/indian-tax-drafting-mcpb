<div align="center">

<img src="docs/banner.png" width="820"/>

**Drafting connector for India's Direct-Tax forums — CIT(A), ITAT, DRP, the High Court Tax Bench, PCIT and CIT.**

Visit the live site: [wolfgangrush.github.io](https://wolfgangrush.github.io)

<p>
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT"/>
  <img src="https://img.shields.io/badge/Model_Context_Protocol-MCPB-blue.svg" alt="MCP Bundle"/>
  <img src="https://img.shields.io/badge/Jurisdiction-India-orange.svg" alt="Jurisdiction: India"/>
  <img src="https://img.shields.io/badge/Domain-Direct_Tax-blueviolet.svg" alt="Domain: Direct Tax"/>
</p>

</div>


# wolfgang_rush — Indian Direct-Tax Appellate Drafting

**MCPB Desktop Extension** for Indian advocates using Claude Desktop App. Runs local MCP tools; zero data collection by the publisher.

> *Also available as a Claude Code Plugin:* *[github.com/Wolfgangrush/indian-tax-drafting](https://github.com/Wolfgangrush/indian-tax-drafting)*

## What this connector does

Form 35 CIT(A), Form 36 ITAT, Form 10A Section 12A, Section 148A reopening (Ashish Agarwal), 263/264 revision (Malabar Industrial), 271/270A penalty, 144C DRP, 201 TDS, 260A HC. Six-agent local pipeline.

## Case types

- `cit-appeals-form-35` — Form 35 CIT(A) appeal under Section 246A IT Act
- `itat-appeal-form-36` — Form 36 ITAT appeal under Section 253 IT Act
- `high-court-appeal-section-260a` — HC tax appeal under Section 260A IT Act on substantial question of law
- `section-12a-registration-form-10a` — Form 10A Section 12A registration application for charitable trusts
- `section-144c-drp-objection` — Section 144C DRP objection (transfer pricing / corporate)
- `section-148a-reopening-objection` — Section 148A objection in Ashish Agarwal transitional regime
- `section-201-tds-default-reply` — Reply to Section 201 TDS-default order
- `section-263-revision-objection` — Section 263 revision objection on Malabar Industrial twin-condition
- `section-264-revision-application` — Section 264 revision application to PCIT / CIT
- `section-271-270a-penalty-reply` — Section 271 / 270A penalty reply

## Install

1. Claude Desktop App → **Settings → Extensions → Install Extension**
2. Select `wolfgang-indian-tax-drafting.mcpb`
3. Enable

## System requirements

Claude Desktop App ≥ 0.10.0 · Python ≥ 3.10 · `pandoc` for .docx · `pdftotext` for PDF case-files (optional)

## Privacy

Zero data collection by the publisher (`wolfgang_rush`). However, **case documents you load are sent to the AI model you use (Claude or Gemini), and the model sees real names, numbers, and figures.** There is no built-in pseudonymisation gateway or local-only re-substitution pass. Remove or mask client identifiers before loading documents if confidentiality requires it (the separate `pseudonymisation-gateway` repository can be used by hand as an optional manual step). Canonical policy: **<https://wolfgangrush.github.io/privacy/>**


## Architecture · how the six agents work

This connector runs a strict six-agent pipeline (MCP tools execute locally on your machine; your AI model processes the prompts and loaded documents):

| Agent | What it does | Output |
|---|---|---|
| **Reader** | Reads every input document. Extracts facts with per-document audit log and optional `[Placeholder]` drafting labels (drafting aid only, NOT a privacy control). Checks `case-config.md` and optional `laws/` PDFs (warns if missing). | `case-facts.md` |
| **Format** | Loads the case-type-specific skill + `case-config.md` + pleading base. Maps Reader's facts into the format structure. | `format-shell.md` |
| **Drafter** | Writes the first complete draft — Cause Title, Statutory Opening, Synopsis, Statement of Facts, Grounds, Prayer, Verification, Counsel Block, Index, Annexure List. | `draft-v1.md` + `draft-v1.docx` |
| **Verifier** | Anti-hallucination firewall. Compares draft-v1 against case-facts.md fact-by-fact. Flags hallucinated dates, fabricated citations, unsupported assertions, orphan annexure markers, missing factual basis. | `verification-report.md` |
| **Refiner** | Applies every Verifier flag. Polishes language to formal Indian pleading register. Enforces Registry formatting. Strips AI-style markers. | `draft-v2.md` + `draft-v2.docx` |
| **Overseer** | Reads draft-v2 with opposing-counsel lens. Finds weak prayers, contradictory facts, attackable defects, missing limbs of argument. Suggests hardening. | `opposing-notes.md` + `final-draft.md` + `final-draft.docx` |

The pipeline is **forced by the connector itself** — the `get_agent_instructions()` tool is the mandatory first call when you ask for a draft and returns a 12-step orchestration script that names every agent's tool call. The Drafter cannot legitimately produce final output without the Reader having saved `case-facts.md` first. The `save_artifact` tool's allow-list rejects standalone python-docx or JavaScript generator scripts.

→ **Full pipeline architecture: [wolfgangrush.github.io/mcpb/agents/](https://wolfgangrush.github.io/mcpb/agents/)**

## Drafting placeholders — what gets labelled (NOT a privacy control)

The Reader agent can optionally label sensitive direct-tax fields in `case-facts.md` with structural `[Placeholder]` markers as a **drafting aid** (NOT a privacy control — every agent and the AI model you use see the real values in loaded documents and `case-facts.md`):

- **Assessee / party identifiers** — Assessee, Authorised Signatory, Third-Party names → `[Assessee-A]`, `[Authorised-Signatory-Placeholder]`, `[Third-Party-A]`
- **Government & tax identifiers** — PAN, Aadhaar-linked-PAN status, TAN, DIN → `[PAN-Placeholder]`, `[Aadhaar-Linked-PAN-Status]`, `[TAN-Placeholder]`, `[DIN-Placeholder]`
- **Authority & forum identifiers** — Assessing Officer designation, Faceless Centre / Circle / Range → `[AO-Designation-Placeholder]`, `[Faceless-Centre-Placeholder]`
- **Addresses** — Registered / business addresses → `[Address-Placeholder]`
- **Financial & quantum figures** — Total income assessed, Section 156 demand, additions/disallowances, penalty quantum, TDS default quantum, TP adjustment → `[Total-Income-Assessed]`, `[Demand-Placeholder]`, `[Quantum-Placeholder-1]`, `[Penalty-Quantum-Placeholder]`, `[TDS-Default-Placeholder]`, `[TP-Adjustment-Placeholder]`
- **Order & notice dates** — Return filing, notice, show-cause, order, and service dates → `[Date-of-Order-Placeholder]`, `[Date-of-Service-Placeholder]`, `[Date-of-Demand-Notice]`

This connector does **not** perform automatic pseudonymisation, does **not** run a three-layer privacy firewall, and does **not** perform local-only re-substitution inside `save_draft_as_docx`: case documents you load are sent to the AI model you use (Claude or Gemini), and the model sees real names, numbers, and figures. If confidentiality requires masking client identifiers, remove or mask them before loading documents (you may optionally use the separate `pseudonymisation-gateway` repository by hand as a manual step).

→ **Full pipeline documentation: [wolfgangrush.github.io/mcpb/agents/](https://wolfgangrush.github.io/mcpb/agents/)**

## ⚖️ DPDP Act 2023 — what this means for you

**Publisher position.** wolfgang_rush, in its capacity as software publisher, is **neither a Data Fiduciary nor a Data Processor** under the DPDP Act 2023 in respect of this connector. The connector's MCP server tools run on your machine. There is no wolfgang_rush server, no telemetry, no API endpoint that the publisher controls. Section 2(i) requires "determining purpose and means of processing" — wolfgang_rush determines neither.

**User position.** You — the advocate using this connector — are the **Data Fiduciary** for your own client's personal data. This was true before installing the connector and remains true after. Your obligations under Sections 4, 5, 6, 8, 9, 11, 13 of the DPDP Act 2023 continue independent of this connector.

**What the connector helps with.** The Reader's per-document audit log supports data-accuracy review (Section 8(8)). Because this connector sends loaded documents to the AI model you use (Claude or Gemini) without automatic pseudonymisation, if you require pre-model masking as a Section 8(5) safeguard, remove or mask client identifiers manually before loading documents (or optionally use the separate `pseudonymisation-gateway` repository by hand). The Section 17(2)(a) exemption ("personal data processed for the purposes of any legal proceeding") also remains relevant to advocate processing.

**What the connector does not do.** It does not pseudonymise documents or prevent real identifying data from reaching your AI model, and it does not, by itself, satisfy any DPDP notice / consent / grievance-redressal obligation. Those remain yours to operationalise. It does not cover Anthropic's or Google's position as the LLM operator — that is governed by your AI provider's own terms.

→ **Full DPDP applicability analysis: [wolfgangrush.github.io/mcpb/dpdp/](https://wolfgangrush.github.io/mcpb/dpdp/)**

## Multilingual install guides

[हिन्दी](https://wolfgangrush.github.io/mcpb/hi/) · [मराठी](https://wolfgangrush.github.io/mcpb/mr/) · [தமிழ்](https://wolfgangrush.github.io/mcpb/ta/) · [తెలుగు](https://wolfgangrush.github.io/mcpb/te/) · [বাংলা](https://wolfgangrush.github.io/mcpb/bn/) · [ગુજરાતી](https://wolfgangrush.github.io/mcpb/gu/) · [ಕನ್ನಡ](https://wolfgangrush.github.io/mcpb/kn/) · [ਪੰਜਾਬੀ](https://wolfgangrush.github.io/mcpb/pa/) · [മലയാളം](https://wolfgangrush.github.io/mcpb/ml/) · [اردو](https://wolfgangrush.github.io/mcpb/ur/)

## ⚠️ AI verification disclaimer · 🔒 Confidentiality notice

> **⚠️ AI can make mistakes — please verify the information before filing.**
> Every draft produced by this connector is a STARTING POINT. The Verifier
> agent runs an anti-hallucination firewall and the Overseer agent runs an
> opposing-counsel review, but neither replaces an advocate's independent
> verification of statutory references, citation accuracy, factual fidelity,
> and Registry-formatting compliance with the user's High Court / forum.
> The advocate filing the pleading remains responsible for the contents.
>
> **🔒 Confidentiality notice — no automatic pseudonymisation.** Case
> documents you load into the conversation or via `read_case_folder` are sent
> to the AI model you use (Claude or Gemini), and the model sees real names,
> numbers, and figures. Any `[Placeholder]` labels in `case-facts.md` are a
> drafting aid only, NOT a privacy control. Remove or mask client identifiers
> before loading documents if confidentiality requires it (the separate
> `pseudonymisation-gateway` repository can be used by hand as an optional
> manual step).

## Examples

Three example prompts that demonstrate core functionality. Full prompt text with expected tool sequence is in `SAMPLE-CASES/README.md`.

- *"Draft a CIT(A) Form 35 appeal challenging a Section 143(3) assessment order."*
- *"Draft an ITAT Form 36 appeal challenging a CIT(A) order."*
- *"Draft a Section 148A objection to a reopening notice."*

See `SAMPLE-CASES/README.md` for the full prompt text and the expected tool-call sequence the Anthropic reviewer can use to exercise the pipeline end-to-end.

## License

MIT.

## Publisher

**wolfgang_rush** — independent open-source legal-tech publisher. Contact: wolfgangrush@gmail.com

## Source

<https://github.com/Wolfgangrush/indian-tax-drafting-mcpb>

## Sample cases

See `SAMPLE-CASES/`.
