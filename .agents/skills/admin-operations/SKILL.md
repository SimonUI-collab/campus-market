---
name: admin-operations
description: Use When working on administrator dashboards, admin access, role permissions, user and listing administration, moderation queues, administrative records or operational reporting; covers admin-operations/**.
---

Load When: A task changes an administrator-facing workflow or controls access to administrative actions.
skip when: The task is a user-facing verification submission, ordinary buyer-seller interaction or transaction implementation without admin tooling.

## Purpose
Guide administrative tools while preserving the authority boundaries and roles in the PRD. Do not create a new permission policy inside this skill. Follow AGENTS.md for engineering rules.

## Instructions
1. Read the relevant PRD sections for the admin feature and roles involved.
2. Inspect existing admin routes, components and access-control patterns.
3. Identify the role and action required; check whether the PRD clearly authorises it.
4. If permission ownership or precedence is unclear, stop and request the approved permission matrix. Do not infer role powers.
5. Enforce authorisation at a trusted boundary, not only by hiding buttons.
6. Keep sensitive admin actions attributable and reviewable using an approved project approach.
7. If no approved approach exists for recording sensitive actions, report the gap and request approval before inventing a mechanism.
8. Do not expose verification documents, private messages or financial details to unauthorised roles.
9. Keep moderation separate from transaction decisions. For payout, refund or dispute outcomes, use transaction-safety and respect its manual gate.
10. Do not add bulk actions, impersonation, exports or destructive controls without approval.
11. Test permitted and denied role/action combinations and relevant audit behaviour.
12. Run applicable checks and report permission gaps or unverified assumptions.

## Done checklist
- [ ] Relevant PRD admin requirements reviewed.
- [ ] Role/action authority is explicit, not guessed.
- [ ] Trusted-boundary access checks are present.
- [ ] Sensitive information limited to authorised roles.
- [ ] Audit-record requirements follow an approved approach.
- [ ] Extra or destructive capabilities not added without approval.
- [ ] Relevant allow/deny tests run.
- [ ] Gaps and verification results reported.

## Example
For a verification review queue, build it for the authorised verification role. If asked to let another role approve student identity, stop and request clarification.

## Skill Triggers
Load for admin dashboards, admin access, permission checks, user management, verification administration, listing moderation, category or advert administration, dispute oversight, transaction monitoring or admin activity records.