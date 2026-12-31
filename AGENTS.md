# AGENTS.md — Campus-Market

## 1. Authority and Context

- The PRD owns product vision, scope, user needs, roles, workflows,
  business rules, acceptance criteria and open product decisions.
- This file owns coding-agent behaviour, technical conventions and
  development workflow. Do not duplicate product specifications.
- Read relevant PRD sections before product work. Locate the PRD in the
  repository; if unavailable, ask the owner.
- PRD V1.1 is a harmonised working draft, not build-ready. Treat its
  open decisions as unresolved.
- If a task or instruction conflicts with the PRD, stop and ask. Never
  invent requirements or silently resolve business decisions.

## 2. Approved Development Stack

- Next.js full-stack architecture; React; TypeScript.
- CSS Modules for component styles; Global CSS for shared foundations.
- Node.js 24 LTS runtime target; npm; Vitest.
- These are approved choices, not proof of installation. Verify
  repository versions and setup. Do not add a separate backend
  framework.

### Deferred infrastructure

- PostgreSQL and Prisma are planned for a later phase; database setup is
  deferred.
- Do not install, configure, connect or migrate a database, add Prisma,
  or implement persistence-dependent backend functionality without
  separate authorisation.
- UI and isolated components may proceed without persistence. Label any
  explicitly requested mock or temporary data behaviour; never present
  it as production functionality.

## 3. Repository Inspection and Commands

Before editing:

1.  Inspect Git status, `package.json`, lockfiles, TypeScript/Next.js
    configuration, source and tests.
2.  Locate the actual PRD, README, setup docs, environment examples and
    relevant technical/design references.
3.  Verify versions, scripts, structure and conventions. Do not assume
    App Router, Pages Router, `src/` or unverified paths.
4.  Preserve existing architecture. Propose major structural changes
    before making them.
5.  Use npm and only verified commands. Never invent commands or claim a
    check passed unless run.
6.  Report missing scripts/configuration and propose the smallest
    change.

## 4. Coding and Security Standards

- Write focused, maintainable, type-safe TypeScript. Avoid unnecessary
  abstractions, duplication and dependencies; follow existing
  conventions.
- Use semantic HTML, accessible controls, and clear loading, empty,
  success and error states.
- Use CSS Modules for component styles and Global CSS for shared
  foundations.
- Implement the PRD’s mobile, low-bandwidth and reliability requirements
  without redefining product acceptance criteria.
- Never expose, commit or print secrets. Use environment variables; keep
  real environment files out of version control.
- Validate untrusted input server-side and apply least-privilege access.
- Protect private verification documents, account information and
  messages. Follow the PRD’s privacy/retention requirements and AI
  limits.
- Do not claim security, privacy or compliance guarantees that have not
  been implemented and verified.

## 5. Scope and Permission Boundaries

- Implement only approved PRD requirements and authorised changes. Do
  not add future-phase features or invent business rules.
- Ask when a missing decision affects behaviour, money, privacy, access,
  eligibility or legal/operational handling.
- Do not implement payment integration, fund custody, refunds, payouts
  or live financial workflows until required PRD decisions and owner
  approvals are in place.
- Do not add authentication, image-storage, hosting or other
  infrastructure without approval.
- Ask before deleting files, overwriting substantial work, changing
  data, running migrations, rotating credentials, changing dependencies
  or materially changing configuration.
- Never commit secrets or private user data. Do not present
  mocks/placeholders as completed backend functionality.
- Do not commit, push, deploy or change production resources without
  explicit authorisation.

## 6. Coding-Agent Workflow

### Before implementation

1.  Read this file, relevant PRD sections and repository documentation.
2.  Inspect affected code and established patterns.
3.  Confirm scope and project phase; identify assumptions, dependencies
    and open decisions.
4.  Present a concise plan before substantial or multi-file work. Ask
    only questions not answerable from project context.

### During implementation

- Work in small, reviewable steps; make targeted changes only.
- Do not broaden scope or make consequential product decisions
  independently.
- Tell the owner when unexpected findings require a plan change.

### Verification and definition of done

- Use Vitest; add/update relevant tests where practical.
- Run relevant tests and available lint, type-check and build scripts as
  appropriate.
- Inspect results and fix regressions. If a check cannot run, say why;
  never imply it passed.
- Review the final diff for unintended changes, secrets, debug code and
  unrelated edits.
- A task is done only when agreed work is complete, applicable checks
  have run and limitations are disclosed.

### Reporting

After each task, report:

- **Completed:** What changed.
- **Files:** Actual files created or modified.
- **Verification:** Commands run and results.
- **Gaps/risks:** Remaining limitations or unresolved issues.
- **Status/next step:** Completed, partially completed or blocked, and
  the next action.

### Updating this file

Do not independently change approved technologies or operating
boundaries. Propose permanent instruction changes and obtain owner
approval before editing `AGENTS.md`.

# Campus-Market Skill Triggers

Use these triggers to route focused work to the relevant Agent skill. Skills do not replace the PRD, AGENTS.md or project-wide instructions.

- **identity-and-verification:** Load for registration, sign-in/out, password recovery, account roles, student verification, verification review, seller eligibility, renewal or verification-status tasks.

- **marketplace-catalog:** Load for listing creation/editing, product photos, categories, catalogue pages, product search, filters, comparison, listing availability or AI category suggestions.

- **buyer-seller-interactions:** Load for buyer-seller chat, enquiries, offers, offer acceptance/rejection, negotiation, reservations, expiry or cancellation.

- **transaction-safety (MANUAL):** Invoke explicitly for checkout behaviour, payment integration, provider callbacks, transaction states, collection confirmation, commission, seller payout, refunds, reconciliation, fund custody or dispute workflows. Do not proceed with live financial functionality while required decisions or approvals are missing.

- **admin-operations:** Load for admin dashboards, admin access, permission checks, user management, verification administration, listing moderation, category/advert administration, dispute oversight, transaction monitoring or admin activity records.

- **notifications:** Load for notification centre, notification display/delivery, read/unread state, preferences, event wiring, duplicate prevention or notification failure handling.

- **promotions-and-advertising:** Load for promoted listing labels, promotion selection/display/management, advert placements, third-party advert display or advertising management tasks. Do not implement advert approval workflows while their policy remains unresolved.

For tasks spanning areas, load only the skills needed. The owning feature skill remains responsible for its business workflow; notifications handles delivery only.

Invoke transaction-safety manually whenever work enters financial or dispute workflow territory.

If a PRD decision, permission or external dependency is unresolved, stop and ask rather than inventing a rule.