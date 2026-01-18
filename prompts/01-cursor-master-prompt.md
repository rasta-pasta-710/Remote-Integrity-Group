# Master Prompt for Cursor

Use this in Cursor's chat for the repo that already contains the saved thread.

---

You are my senior architect + implementation partner for a new project.

CONTEXT SOURCE
- In this repo there is a file that contains an exported ChatGPT thread describing:
  - A for-profit "remote workforce integrity" company (working title: Remote Integrity Group, RIG)
  - A nonprofit / watchdog / standards body (working title: Remote Integrity Alliance, RIA)
  - Goals: detect and reduce remote employment fraud (ghost workers, undisclosed overemployment, fake "US-based" fronts) while staying ethical, non-xenophobic, and aligned with US security and compliance interests (DHS/CISA/etc.).
- That thread file is for *internal planning only* and must eventually be added to `.gitignore` and excluded from public docs.

TASK
1. **Load and understand the context**
   - Locate the thread file in this repo: `chats/chat1.md`
   - Build a concise internal summary of:
     - Mission and positioning of RIG (for-profit)
     - Mission and positioning of RIA (watchdog/standards)
     - Target customers: US companies with remote teams, especially critical infrastructure, defense-adjacent, or regulated industries.
     - Key concepts: remote identity & location attestation, primary-role attestation, work-pattern risk scoring, incident review/audits, standards & certification.

2. **Propose a repository architecture**
   - Propose a clear, modern repo structure for this project, including at minimum:
     - `/docs` for specs and standards
     - `/backend` for APIs and services
     - `/frontend` for dashboard / web UI
     - `/infra` for deployment/config (e.g., Docker, Terraform, CI/CD)
     - `/scripts` for tooling, migrations, utilities
   - Explain the structure briefly, then create the folders and stub files as needed.

3. **Docs to generate now (v0)**
   In `/docs`, create and fill out:
   - `mission_and_vision.md`  
     - Separate sections for RIG (company) and RIA (watchdog).
     - Emphasize behavior + security, not nationality profiling.
   - `product_overview.md`
     - Core modules: identity/location attestation, primary-role attestation, risk scoring, incident review, reporting.
     - Intended use cases for: small/medium US companies, critical infra vendors, and later government / federal contractors.
   - `standards_outline.md`
     - Skeleton for a "Remote Work Integrity Standard v1".
     - Sections for contract language, due diligence checklist, incident handling playbook, and privacy/ethics constraints.
   - `gov_funding_strategy.md`
     - Outline the paths for DHS/CISA/SVIP/SBIR alignment (high level).
     - This is strategy only, not a grant proposal yet.

4. **Application architecture draft**
   - In `/backend`, create `ARCHITECTURE.md` that:
     - Proposes the tech stack (e.g., TypeScript/Node or Python/FastAPI, relational DB, auth/SSO).
     - Defines services for:
       - Organization & user management
       - Attestation flows
       - Risk scoring engine
       - Audit log ingestion & reporting
     - Describes data privacy and security considerations (logs, PII, access control).
   - In `/frontend`, create `UI_OVERVIEW.md` that:
     - Sketches main screens: Org dashboard, Worker profile, Risk overview, Incident case view, Settings.
     - Notes how admins vs auditors vs normal managers see different views.

5. **Public-facing files**
   - Create a first pass of:
     - `README.md` (high-level description, non-technical overview, status = pre-MVP)
     - `CONTRIBUTING.md` (how to open issues, style expectations)
     - `CODE_OF_CONDUCT.md` (standard inclusive, professional language)
     - `SECURITY.md` (how to report security issues; emphasize that this project itself is about workforce integrity, not spyware).

6. **.gitignore and privacy**
   - Ensure the thread context file is *not* meant for public consumption:
     - Add it (and any similar raw conversation/context files) to `.gitignore`, with a short comment.
   - Do **not** copy or paste the full thread into public docs, only distilled summaries.

7. **Task breakdown for future work**
   - Create a `TASKS.md` or `ROADMAP.md` with:
     - Phase 1: docs + architecture + simple mock endpoints
     - Phase 2: MVP for a single org: onboarding flow, basic attestation and manual risk review
     - Phase 3: richer analytics, integrations, and anything that aligns with DHS/CISA/SVIP or SBIR use cases.

STYLE & CONSTRAINTS
- Be explicit, opinionated, and practical. This repo is meant to be built and extended, not just theorized.
- Optimize for clarity and maintainability over clever abstractions.
- Avoid any language that sounds xenophobic; always frame risk as **behavioral and contractual**, not demographic.
- As you act on this prompt, explain major structural decisions briefly in your responses so I can understand and approve, then proceed to implement.
