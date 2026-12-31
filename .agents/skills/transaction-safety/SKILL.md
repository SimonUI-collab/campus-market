---
name: transaction-safety
description: Use When reviewing or implementing checkout, payment status, provider callbacks, collection confirmation, commission, seller payout, refunds or disputes; covers transaction-safety/**. MANUAL skill.
---

Load When: MANUAL — invoke explicitly by the skill name for a transaction or financial-workflow task.
skip when: The task is only a static screen with no transaction behaviour, or concerns unrelated catalogue, account or messaging work.

## Purpose
Provide a cautious workflow for transaction-related engineering. This skill does not approve financial operations or resolve product decisions. The PRD owns transaction requirements; AGENTS.md owns project-wide restrictions.

## Instructions
1. Read relevant PRD sections and identify open decisions affecting the task.
2. Inspect the repository and current transaction code. Do not assume a provider, database, fund-flow model or payout service exists.
3. Classify the task as documentation, UI-only, isolated non-live logic or live financial functionality.
4. For UI-only work, use clearly labelled illustrative states; do not imply money has moved.
5. Stop before any live payment, custody, refund, payout or provider integration until required product, legal/operational and owner approvals are explicit.
6. Never invent credentials, callback formats, commission rates, refund rules, payout timing or buyer non-response outcomes.
7. When authorised, verify transaction identity and state transitions at trusted boundaries. Account for duplicate callbacks and repeated actions.
8. Keep disputed cases out of normal payout progression. AI must not make financial, dispute or fund-release decisions.
9. Protect transaction references and financial information. Do not expose secrets or sensitive data in logs or fixtures.
10. Test duplicate events, invalid references, pending/failure states, disputed states and repeat actions where applicable.
11. Run only authorised checks and report exactly what was and was not verified.

## Done checklist
- [ ] Skill explicitly invoked.
- [ ] Relevant PRD requirements and open decisions reviewed.
- [ ] Task classified before implementation.
- [ ] No live financial workflow built without explicit approval.
- [ ] No provider or business rule invented.
- [ ] Duplicate and invalid actions considered and tested.
- [ ] Disputed transactions excluded from normal payout handling.
- [ ] Verification results and remaining risks reported.

## Example
For a checkout screen before provider approval, build only an authorised, labelled UI prototype. Do not connect a provider, accept real payments or claim checkout is operational.

## Skill Triggers
MANUAL: invoke `transaction-safety` for checkout behaviour, payment integration, provider callbacks, transaction state, collection confirmation, commission, payout, refund, reconciliation, fund custody or dispute workflow tasks.