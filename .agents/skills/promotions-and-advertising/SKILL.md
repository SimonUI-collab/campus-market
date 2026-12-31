---
name: promotions-and-advertising
description: Use When working on promoted product listings, promotion selection and display, advertising placements, third-party advert display or advert administration; covers promotions-and-advertising/**.
---

Load When: A task changes paid listing visibility or the display and administration of third-party advertisements.
skip when: The task only changes ordinary listing creation, general admin navigation or live payment processing.

## Purpose
Guide promotion and advertising features while leaving commercial decisions and payment operations with their approved sources and owners.

## Instructions
1. Read the relevant PRD sections for student listing promotions and third-party advertising.
2. Follow AGENTS.md and inspect existing listing display and admin patterns before changing them.
3. Keep promoted listings visibly distinguishable from ordinary listings.
4. Keep third-party advertisements distinguishable from products and within approved placement areas.
5. Do not obstruct search, checkout or other essential user journeys.
6. Do not invent prices, durations, refund conditions, advertiser eligibility, billing arrangements or prohibited-ad policies.
7. If the task depends on an unresolved commercial or policy decision, stop and ask.
8. Do not implement an advert approval workflow until its policy and responsibilities are approved.
9. For real payment or refund behaviour, invoke the manual transaction-safety skill; do not implement payment handling here.
10. For admin permission questions, consult the PRD and admin-operations skill. Do not grant roles extra powers.
11. Test labels, placement, visibility and relevant empty/unavailable states. Test moderation states only where an approved policy exists.
12. Run applicable checks and clearly report mock or unimplemented commercial behaviour.

## Done checklist
- [ ] Relevant PRD requirements checked.
- [ ] Promoted listings and adverts clearly distinguishable.
- [ ] Essential journeys remain unobstructed.
- [ ] No pricing, billing or advert policy invented.
- [ ] No unapproved advert approval workflow introduced.
- [ ] Live financial behaviour delegated to transaction-safety.
- [ ] Admin permissions not assumed.
- [ ] Checks and limitations reported.

## Example
For a promoted listing card, add a clear promotion label to the existing listing presentation. Do not decide its price or duration.

## Skill Triggers
Load for promoted listing badges, promotion selection/display/management, advert placements, third-party advert display or advertising management tasks.