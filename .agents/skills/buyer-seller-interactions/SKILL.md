---
name: buyer-seller-interactions
description: Use When working on buyer-seller messaging, conversations, enquiries, price offers, negotiation, reservations or collection coordination; covers buyer-seller-interactions/**.
---

Load When: A task changes communication or pre-purchase coordination between a buyer and seller.
skip when: The task is solely about account verification, catalogue discovery, payment execution, payout, dispute decisions or notification infrastructure.

## Purpose
Keep buyer-seller interaction features consistent with approved product flows. Product rules remain in the PRD; general engineering rules remain in AGENTS.md.

## Instructions
1. Read the relevant PRD sections for messaging, offers and reservations.
2. Inspect existing conversation, listing and interaction code before editing.
3. Confirm which participants and listing or transaction context the interaction belongs to.
4. Restrict access so users can only access conversations and actions they are authorised to use.
5. Keep messages, offers and reservations associated with the correct participants and product. Do not infer missing business rules.
6. Preserve accepted offer amounts and their association with the relevant listing.
7. Check existing reservation availability and expiry behaviour. Do not invent exceptions, grace periods or extra states.
8. Keep direct collection arrangements between buyer and seller within the approved product scope.
9. If notification delivery is part of the task, use the notifications skill for that part; do not rebuild notification infrastructure here.
10. If a flow depends on unresolved payment, eligibility, retention or dispute policy, stop and ask.
11. Add focused tests for access, conflicting actions, expiry and state changes; run applicable checks.

## Done checklist
- [ ] Relevant PRD requirements checked.
- [ ] Existing implementation inspected.
- [ ] Conversation and action access appropriately restricted.
- [ ] Offers and reservations linked to the correct listing and users.
- [ ] No new negotiation or reservation policy invented.
- [ ] Collection coordination remains within the approved flow.
- [ ] Relevant edge cases tested.
- [ ] Checks and limitations reported.

## Example
When a buyer submits a different price, associate the offer with the correct listing and seller. Preserve the agreed amount if accepted; do not add automatic counter-offers without approval.

## Skill Triggers
Load for chat, buyer-seller conversations, enquiries, offer submission/acceptance/rejection, negotiation, reservation creation, expiry or cancellation tasks.