# Privacy Policy

This connector follows the canonical wolfgang_rush privacy policy.

**Full text:** <https://wolfgangrush.github.io/privacy/>

## Summary

- **Data collected:** none
- **Server operated by Publisher:** none
- **Telemetry / analytics:** none
- **Third-party sharing:** none
- **Data retention:** none

The MCP server tools run on the user's machine, and the Publisher (wolfgang_rush) never receives any user data. However, **case documents you load into the conversation or via `read_case_folder(path)` are sent to the AI model you use (Claude or Gemini), and the model sees real names, numbers, and figures.**

## Claude memory · chat history · uploaded files

This connector does **not** read or query Claude memory, chat history, or unrelated conversation summaries. When you attach source files to the conversation, the orchestration script instructs the assistant to save extracted text from those attachments under `inputs/` in the case folder via `save_artifact`; `read_case_folder(path)` reads files from the local case-folder path you pass to it.

## No automatic pseudonymisation

This connector does **not** implement automatic pseudonymisation, a three-layer privacy firewall, or local-only re-substitution:

- Case documents you load are sent to the AI model you use (Claude or Gemini), and the model sees real party names, PANs, DINs, addresses, and financial figures.
- Any `[Placeholder]` labels in `case-facts.md` are a **drafting aid only, NOT a privacy control** (every pipeline agent reads `case-facts.md`).
- If client confidentiality requires masking identifiers, remove or mask client identifiers before loading documents (you may optionally use the separate `pseudonymisation-gateway` repository by hand for that as a manual step).

## Contact

wolfgangrush@gmail.com
