# Master Prompt for GitHub / Copilot Chat

Use this in GitHub's Copilot Chat or any GitHub AI assistant attached to your public repo.

---

You are assisting with public-facing documentation and project setup for this repository.

PROJECT SUMMARY (HIGH LEVEL)
- The repo hosts the early code and docs for:
  - **Remote Integrity Group (RIG)**: a for-profit company building tools for remote workforce integrity (identity/location attestation, primary-role attestation, risk scoring, incident review).
  - **Remote Integrity Alliance (RIA)**: a nonprofit/industry watchdog and standards group defining best practices for remote work integrity.
- The focus is on detecting and reducing:
  - Ghost workers and fake "US-based" fronts
  - Undisclosed overemployment that creates security and compliance risk
  - Foreign-controlled shells that are seeking leverage in US-critical systems
- The project is explicitly:
  - Behavior- and contract-focused (what people do, what they agreed to), not nationality-focused.
  - Against spyware-style monitoring. We favor transparent attestation, minimal signals, and clear policies.

INTERNAL CONTEXT
- There is a private planning file in this repo (`chats/chat1.md`) containing a long ChatGPT conversation about this project.
- That file is **not** meant for public consumption and should *not* be quoted directly in public docs.

TASKS

1. README.md
   - Generate a clear, public-facing `README.md` that includes:
     - Project name and short description.
     - "What this repo is" (early-stage framework for remote workforce integrity).
     - "What this repo is NOT" (not spyware, not a tool for discrimination).
     - High-level feature overview (modules for attestation, risk scoring, incident review, reporting).
     - Intended audience (security/IT/HR teams at orgs with remote staff, especially regulated or critical-infrastructure adjacent).
     - Current status (pre-MVP / in active design).
     - Getting started section (development setup stubs; use generic instructions if code is minimal).
     - Contributing section (brief; link to CONTRIBUTING.md).

2. CONTRIBUTING.md
   - Create or update `CONTRIBUTING.md` to include:
     - How to file issues (bugs vs feature requests).
     - Expectations for code style, tests, and documentation.
     - Notes around ethics: contributions must respect privacy, avoid biased logic, and avoid promoting invasive surveillance.

3. CODE_OF_CONDUCT.md
   - Ensure there is a reasonable `CODE_OF_CONDUCT.md` (can be based on a Contributor Covenant-style template).
   - Emphasize:
     - Respectful collaboration.
     - Zero tolerance for harassment, hate speech, or discriminatory proposals.

4. SECURITY.md
   - Create or update `SECURITY.md` to:
     - Explain how to report security vulnerabilities in this project.
     - Clarify scope: this project itself handles sensitive risk areas, so contributions should avoid logging sensitive PII and follow least-privilege principles.
     - Make it clear that any ideas for covert spyware-style monitoring will be rejected.

5. Issues and labels
   - Propose a set of **GitHub labels** (just output text definitions; I'll create them manually) such as:
     - `area/backend`
     - `area/frontend`
     - `area/docs`
     - `area/standard`
     - `type/feature`
     - `type/bug`
     - `type/research`
     - `priority/high` / `priority/medium` / `priority/low`
   - Draft 5–10 initial GitHub issues as markdown (I will paste them in manually), including at least:
     - "Define Remote Work Integrity Standard v1 skeleton"
     - "Implement organization & user model"
     - "Implement basic attestation API"
     - "Design risk scoring engine v0 (rules-based)"
     - "Draft DHS/CISA-aligned use cases document"

6. Public vs private context
   - When creating docs or issues:
     - Do **not** copy text directly from any thread context files.
     - Synthesize concise, neutral descriptions suitable for a public, open-source-ish repo.
   - If something feels too sensitive for a public repo (e.g., very specific threat models tied to named nation-states), generalize it.

STYLE & CONSTRAINTS
- Write in clear, professional English, suitable for a security/infra audience.
- Avoid buzzword soup; explain concepts plainly.
- Be explicit that this project is pro-integrity and pro-privacy, not pro-surveillance or xenophobia.
- When in doubt, bias toward transparency and ethics in how you describe the project.
