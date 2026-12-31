---
name: marketplace-catalog
description: Use When working on product listings, listing forms, product images, categories, subcategories, catalogue browsing, keyword search, filters, comparison or AI category suggestions; covers marketplace-catalog/**.
---

Load When: A task changes how products are created, organised, discovered, compared or categorised.
skip when: The task is only about messaging, transactions, admin operations, notifications or unrelated styling.

## Purpose
Guide catalogue and product-discovery work without duplicating product definitions or general coding standards.

## Instructions
1. Read the relevant PRD sections and acceptance criteria for the requested feature.
2. Follow AGENTS.md and inspect existing implementation, data shapes and UI patterns. Do not assume a database, storage service, route structure or package.
3. Keep the change limited to the approved behaviour.
4. Preserve the distinction between seller-entered information and system-generated suggestions.
5. For image work, inspect current upload handling and failure states. Do not add image-storage infrastructure without approval.
6. For search, filtering and comparison, use approved fields and behaviour; do not invent ranking or recommendation rules.
7. Keep AI category suggestions reviewable and optional. Do not expand AI into moderation, verification or financial decisions.
8. Do not present mock catalogue data as production functionality. Use clearly labelled mocks only when explicitly requested.
9. Add focused tests for validation, unavailable items, combined filters and relevant failures.
10. Run applicable checks and report limitations.

## Done checklist
- [ ] Relevant PRD requirements checked.
- [ ] Existing repository patterns followed.
- [ ] No product fields, categories or ranking rules invented.
- [ ] Image and input failure states considered.
- [ ] AI output remains a suggestion.
- [ ] Relevant tests and checks run.
- [ ] No unrelated feature changed.

## Example
For an edit-listing screen, use existing form patterns and approved editable fields. Do not add extra listing attributes or a new image-hosting provider.

## Skill Triggers
Load for listing creation/editing, product photos, category selection, catalogue pages, product search, filters, comparison, listing availability or AI category-suggestion tasks.