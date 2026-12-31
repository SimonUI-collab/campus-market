---
name: identity-and-verification
description: Use When working on registration, login, password recovery, account roles, student eligibility, student verification or renewal; covers identity-and-verification/**.
---

Load When: A task changes or reviews identity, account-access or student-verification behaviour.
skip when: The task only changes unrelated marketplace features, styling or general project configuration.

## Purpose
Apply identity-related requirements consistently. The PRD remains the product source of truth; AGENTS.md remains the source of project-wide engineering rules.

## Instructions
1. Read the relevant PRD sections for registration, verification, seller eligibility and open decisions.
2. Inspect existing identity code and follow repository patterns. Do not assume routes, providers, storage or architecture.
3. Map the requested change to the relevant user journey and acceptance criteria.
4. If the task depends on an unresolved decision, external identity provider, sensitive-document policy or persistence, stop and ask. Do not invent a policy or infrastructure.
5. Keep buyer access and student-seller privileges distinct wherever the approved requirements require it.
6. Enforce access at a trusted boundary; hiding interface controls is not sufficient.
7. Minimise exposure of verification information. Keep sensitive details out of logs, fixtures and public responses.
8. Do not expose verification documents to users or administrators without approved access.
9. Add focused tests for permitted, denied, expired, rejected and relevant edge states.
10. Run applicable project checks and report anything that could not be verified.

## Done checklist
- [ ] Relevant PRD requirements and open decisions checked.
- [ ] Existing project patterns inspected.
- [ ] No eligibility, document or retention policy invented.
- [ ] Sensitive information protected.
- [ ] Access behaviour tested at the appropriate boundary.
- [ ] Applicable checks run and results reported.
- [ ] No unrelated behaviour changed.

## Example
For a student-verification status screen, use the PRD's approved status behaviour and existing account patterns. If the task requires deciding which new documents are acceptable, stop and ask.

## Skill Triggers
Load for registration, sign-in/out, password recovery, account roles, student verification, verification review, seller eligibility, renewal or verification-status tasks.