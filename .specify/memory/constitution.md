<!--
SYNC IMPACT REPORT
==================
Version change: (uninitialized template) → 1.0.0
Bump rationale: Initial ratification of the project constitution from the template.
                MAJOR baseline (1.0.0) established for first concrete adoption.

Modified principles:
  - [PRINCIPLE_1_NAME] → I. Security by Design
  - [PRINCIPLE_2_NAME] → II. Maintainable Simplicity (YAGNI)
  - [PRINCIPLE_3_NAME] → III. Code Quality & Consistency
  - [PRINCIPLE_4_NAME] → IV. Single-Origin Architecture Integrity
  - [PRINCIPLE_5_NAME] → V. Incremental, Testable Delivery

Added sections:
  - Security & Technology Constraints (was [SECTION_2_NAME])
  - Development Workflow & Quality Gates (was [SECTION_3_NAME])

Removed sections: None

Templates requiring updates:
  - ✅ .specify/templates/plan-template.md (Constitution Check gate is generic; aligns with new principles — no edit required)
  - ✅ .specify/templates/spec-template.md (no constitution-specific mandatory sections changed — no edit required)
  - ✅ .specify/templates/tasks-template.md (tests remain optional per Principle V — no edit required)
  - ✅ .specify/templates/checklist-template.md (no principle conflicts — no edit required)

Follow-up TODOs: None
-->

# RSS Feed Reader Constitution

## Core Principles

### I. Security by Design

Security is a first-class requirement, not an afterthought, even for a local MVP.

- All untrusted input crossing a system boundary (HTTP request bodies, query
  parameters, and any future feed content) MUST be validated and treated as hostile
  until proven safe.
- Secrets, credentials, and environment-specific values MUST NOT be hard-coded; read
  configuration such as the listening port from the environment
  (`process.env.PORT || 3000`).
- `node_modules/` MUST be excluded from version control via `.gitignore` before the
  first commit; build artifacts and dependency trees are never committed.
- When feed content is fetched and rendered (Extended-MVP and later), any HTML or
  rich content MUST be sanitized before display to prevent stored/reflected XSS;
  raw feed HTML MUST NOT be injected into the DOM.
- Code MUST be written to avoid the OWASP Top 10 categories; any identified insecure
  pattern MUST be fixed before merge, not deferred.

**Rationale**: An RSS reader consumes third-party content by design, making injection
and untrusted-data handling the dominant risk surface even in a minimal POC.

### II. Maintainable Simplicity (YAGNI)

Build the simplest thing that satisfies the current phase; defer everything else.

- The MVP MUST depend on `express` only. Additional dependencies (`rss-parser`,
  `better-sqlite3`, `node-cron`, `sanitize-html`, etc.) are introduced ONLY when the
  phase that requires them begins.
- No frontend framework, bundler, or transpiler is permitted: the frontend MUST be
  plain HTML + vanilla JavaScript with no build step.
- The project structure MUST stay flat and conventional (`server.js`, `public/`,
  `package.json`, `.gitignore`); new abstractions, layers, or helpers MUST be
  justified by a concrete, present need.
- Features beyond the current phase scope (persistence, polling, removal, validation
  depth) MUST NOT be implemented preemptively.

**Rationale**: The project's value is rapid, incremental delivery; unnecessary
complexity slows development and creates maintenance burden without user benefit.

### III. Code Quality & Consistency

Code MUST be readable, consistent, and reviewable.

- Naming MUST be descriptive and consistent across server and client code; functions
  SHOULD have a single, clear responsibility.
- API routes MUST live under the `/api/` prefix and be defined BEFORE any catch-all
  or 404 handler so API calls return JSON, never the HTML page.
- The frontend MUST call the API using relative paths (e.g.,
  `fetch('/api/subscriptions')`); absolute `http://localhost` URLs MUST NOT appear in
  client code.
- `server.js` MUST enable JSON body parsing (`express.json()`) and static serving
  (`express.static('public')`).
- Dead code, commented-out blocks, and unused dependencies MUST be removed before
  merge.

**Rationale**: Consistent, intention-revealing code keeps a single-developer POC
approachable and prevents the architecture from degrading as features are added.

### IV. Single-Origin Architecture Integrity

The application MUST remain a single Node.js + Express process serving both the API
and the static frontend from one origin.

- The frontend and backend MUST NOT be split into separate servers, ports, or
  projects; doing so reintroduces CORS and port coordination that this architecture
  deliberately avoids.
- There MUST be exactly one `package.json` and one start command
  (`"start": "node server.js"`).
- Both UI and API MUST be reachable on the same origin (default
  `http://localhost:3000`).

**Rationale**: Single-origin design eliminates whole classes of configuration and
security complexity (CORS, base URLs, multi-process orchestration), directly serving
the rapid-development goal.

### V. Incremental, Testable Delivery

Work MUST be delivered in independently demonstrable increments aligned to the phase
roadmap.

- Delivery follows the defined phases in order: MVP (add + list subscriptions in
  memory) → Extended-MVP (manual fetch + item display) → Post-MVP enhancements.
- Each increment MUST be independently verifiable: the MVP is complete only when a
  user can add a subscription by URL and immediately see it in the list, and
  `GET /api/subscriptions` returns a JSON array.
- A phase MUST be functionally working and verified (per the local development
  checklist) before work on the next phase begins.
- Automated tests are OPTIONAL for the MVP and introduced (e.g., `vitest`,
  `supertest`) when a phase explicitly calls for them; when added, they MUST be
  runnable from the project root.

**Rationale**: Phased, independently testable slices keep the project demonstrable at
every step and prevent half-finished features from blocking progress.

## Security & Technology Constraints

- **Runtime**: Node.js 20 LTS or later; no global packages, compilers, or build
  tools are required to run the application.
- **Stack**: Express server (`server.js`) serving a static `public/` frontend; no
  client-side framework or build pipeline.
- **Storage**: In-memory only for MVP and Extended-MVP. Persistence (e.g.,
  `better-sqlite3`) is a Post-MVP concern and MUST NOT be added earlier.
- **Configuration**: Port MUST be environment-driven with a `3000` fallback. No other
  hard-coded environment assumptions are permitted.
- **Cross-platform**: Code MUST run identically on Windows, macOS, and Linux; avoid
  OS-specific paths or shell assumptions.
- **Dependency discipline**: Every added dependency MUST map to a current-phase need
  and a clear security/maintenance justification.

## Development Workflow & Quality Gates

- **Version control**: A Git repository with `.gitignore` (including `node_modules/`)
  MUST exist before the first commit.
- **Pre-merge checks**: Before any change is merged, it MUST (1) preserve single-origin
  architecture, (2) introduce no unsanitized untrusted-data path, (3) add no
  out-of-phase dependency or feature, and (4) leave the current phase in a working,
  verifiable state.
- **Local verification**: Changes MUST be validated against the project's local
  development checklist (`npm install` clean, `npm start` serves on the configured
  port, UI loads, `GET /api/subscriptions` returns JSON, no console errors).
- **API-first validation**: API endpoints SHOULD be verified directly (e.g., via
  `curl`) before UI testing to isolate backend behavior.

## Governance

- This constitution supersedes ad-hoc practices and informal conventions for the
  project. When guidance conflicts, the constitution prevails.
- Amendments MUST be proposed with a rationale, recorded in this file, and accompanied
  by a version bump following the policy below. Dependent templates and guidance docs
  MUST be reviewed for alignment when an amendment is made.
- **Versioning policy** (semantic):
  - **MAJOR**: Backward-incompatible governance or principle removal/redefinition.
  - **MINOR**: A new principle or section, or materially expanded guidance.
  - **PATCH**: Clarifications, wording, or non-semantic refinements.
- **Compliance review**: All changes (PRs/reviews) MUST verify adherence to the Core
  Principles and Quality Gates. Any deviation MUST be justified in writing or rejected.
  Use the stakeholder documents in `StakeholderDocuments/` for runtime scope guidance.

**Version**: 1.0.0 | **Ratified**: 2026-06-10 | **Last Amended**: 2026-06-10
