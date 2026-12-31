---
name: notifications
description: Use When working on in-platform notification display, delivery, unread/read state, notification preferences, event-to-notification wiring or failure handling; covers notifications/**.
---

Load When: A task changes how users receive, view or manage in-platform notifications.
skip when: The task only changes a business event without changing notification behaviour, or concerns unrelated form messages.

## Purpose
Handle notification delivery as a shared capability without taking ownership of the business features that produce events.

## Instructions
1. Read the PRD notification requirements and check whether the task depends on the unresolved email-notification decision.
2. Follow AGENTS.md and inspect existing notification components, event patterns and delivery mechanisms. Do not assume a provider or job system.
3. Identify the source event and its owning feature before wiring a notification.
4. Keep content concise; avoid unnecessary verification, private-message or financial details.
5. Preserve clear read/unread states and understandable failure or empty states.
6. Respect the approved distinction between essential and user-controllable notifications; do not invent preference categories.
7. Do not add email, SMS, push services or external infrastructure without approval.
8. Avoid duplicate notifications when the same event is processed more than once, using supported project patterns.
9. Do not claim reliable delivery or persistent notification history unless the implementation supports and verifies it.
10. Test event mapping, access, read state, preferences and repeated events as applicable.
11. Run relevant checks and report any delivery mechanism that remains illustrative or unverified.

## Done checklist
- [ ] PRD notification requirements and open decisions checked.
- [ ] Source event and owning feature identified.
- [ ] No unapproved delivery provider or channel added.
- [ ] Content avoids unnecessary sensitive information.
- [ ] Read/unread and preference behaviour is correct.
- [ ] Duplicate-event behaviour considered and tested.
- [ ] Delivery limitations reported accurately.
- [ ] Checks and limitations reported.

## Example
When a seller accepts an offer, the offer feature owns the acceptance. Use this skill to connect that event to an in-platform notification without reimplementing the offer workflow.

## Skill Triggers
Load for notification centre, notification display/delivery, read/unread state, notification preferences, event wiring, duplicate prevention or notification failure-state tasks.