# CAMPUS-MARKET

## Product Requirements Document V1.1 — Harmonised Working Draft

**Product Owner:** NeutronTECH  
**Initial Launch Environment:** Ahmadu Bello University (ABU), Zaria,
Nigeria  
**Document Status:** Harmonised working draft — not yet build-ready  
**Version:** 1.1  
**Context Audit Revision:** 31 December 2026

### Requirement labels

- **Confirmed:** Approved during product discovery.
- **Recommended:** Proposed improvement from the PRD audit.
- **Assumption:** Believed to be true but not yet verified.
- **Open decision:** Requires founder approval.
- **Future phase:** Excluded from the MVP.

------------------------------------------------------------------------

# LAYER 1: PRODUCT SNAPSHOT

## 1.1 Product Identity

### Product Name

Campus-Market

### Ownership

NeutronTECH.

### Product Description

Campus-Market is a student-focused online marketplace that connects
buyers and sellers within Nigerian university communities, making it
easier to discover, buy and sell new and second-hand products.

### Initial Launch

Ahmadu Bello University, Zaria.

The initial marketplace will serve students across Samaru and Kongo
campuses, students living off-campus and buyers within surrounding Zaria
communities.

The platform will initially operate as a mobile-friendly website.

Native Android and iOS applications are future-phase developments.

### Product Scope

The MVP supports:

- Verified ABU student sellers.
- Student and non-student buyers.
- New and second-hand products.
- Product discovery.
- Product enquiries and messaging.
- Price negotiation.
- Platform-facilitated payments.
- Buyer collection confirmation.
- Seller payouts.
- Dispute management.
- Paid student listing promotions.
- General third-party advertising.
- Administrative management.

Business storefronts and business marketplace functionality are excluded
from the MVP.

## 1.2 The Problem

Students currently rely heavily on WhatsApp groups, statuses and
face-to-face marketing to sell belongings and discover products.

These methods create several problems.

### Seller Problems

- Limited visibility beyond personal contacts.
- Difficulty reaching genuine buyers.
- Excessive negotiation and requests for free items.
- Time spent creating and reposting advertisements.
- Difficulty selling belongings before graduation or relocation.

### Buyer Problems

- Product information is scattered across multiple groups and statuses.
- Finding a particular product can require considerable effort.
- Comparing similar products is difficult.
- Trusting unfamiliar sellers can be challenging.

### Opportunity

Campus-Market provides an organised marketplace where buyers can
discover products, compare listings and purchase from verified student
sellers through a structured transaction process.

## 1.3 Goals and Success Metrics

### Primary Goal

Enable students to sell belongings and other products without depending
entirely on WhatsApp statuses and personal contacts.

### Primary Success Target

Achieve **3,000 successful transactions within the first 12 months after
launch**.

A successful transaction is one where:

1.  The buyer completes payment.
2.  The buyer confirms receipt.
3.  The seller payout is processed.
4.  Campus-Market’s commission is collected.

Transactions that are cancelled, refunded or remain unresolved must not
be counted as successful.

### Supporting Metrics — Recommended

The platform should measure:

- Registered buyers.
- Verified student sellers.
- Active listings.
- Number of paid orders.
- Successful transactions.
- Cancelled and refunded transactions.
- Dispute frequency.
- Average time from listing publication to sale.
- Repeat buyer activity.
- Repeat seller activity.

These metrics support the primary target but do not replace it.

------------------------------------------------------------------------

# LAYER 2: WHO

## 2.1 Target Users

### Sellers

Only verified ABU students may create individual seller listings in the
MVP.

### Buyers

Buyers may include:

- ABU students.
- Parents and guardians.
- University staff.
- Other Zaria residents.
- Other members of the public permitted under the platform’s eligibility
  policy.

Buyers do not need ABU student verification.

### Student Verification

Student sellers must complete the required verification process before
publishing listings.

Newly admitted students may apply for provisional verification using
admission evidence, subject to administrative review.

**Recommended:** Define the exact documents and conditions accepted for
provisional verification before implementation.

## 2.2 User Personas

### Persona 1: Graduating Student Seller

**Goal:** Sell personal belongings before graduation or relocation.

**Challenges:**

- Limited buyer reach.
- Unproductive negotiations.
- Time constraints.
- Difficulty finding genuine buyers.

**Needs:**

- Easy listing creation.
- Buyer discovery beyond personal contacts.
- Price control.
- Offers and negotiation.
- Transaction tracking.

### Persona 2: Budget-Conscious Student Buyer

**Goal:** Find affordable new and second-hand products.

**Challenges:**

- Fragmented product information.
- Difficulty comparing products.
- Uncertainty about seller credibility.

**Needs:**

- Search and filtering.
- Product comparison.
- Seller verification indicators.
- Clear condition descriptions.
- Protected payment process.

### Persona 3: Student Entrepreneur

**Goal:** Reach more potential customers within the university
community.

**Challenges:**

- Limited visibility.
- Dependence on existing customers.
- Difficulty managing enquiries and listings.

**Needs:**

- Listing management.
- Price negotiation.
- Messaging.
- Product discovery.
- Wider student reach.

## 2.3 User Journeys

### Journey A: Seller Registration and Verification

1.  User opens Campus-Market.
2.  User registers with phone number, email and password.
3.  User selects the appropriate account role.
4.  User submits the required student verification information.
5.  Verification Admin reviews the application.
6.  User receives approval or rejection notification.
7.  Approved seller gains access to listing creation.

**Done when:**

- An unverified student cannot publish listings.
- An approved student can access seller functionality.
- Rejected applicants receive a notification.
- Verification decisions are recorded.

### Journey B: Product Listing

1.  Verified seller opens listing creation.
2.  Seller enters product name.
3.  Seller writes a description.
4.  Seller selects condition.
5.  Seller enters asking price in NGN.
6.  Seller selects category and subcategory.
7.  Seller uploads one to three photographs.
8.  System performs required automated checks.
9.  Listing is published if it meets the required conditions.

**Done when:**

- Required fields are validated.
- Sellers cannot upload fewer than one or more than three photographs.
- Sellers can correct suggested categories.
- Successfully published listings appear in product discovery.

### Journey C: Product Discovery

1.  Buyer opens the marketplace.
2.  Buyer searches or browses categories.
3.  Buyer applies filters.
4.  Buyer opens a product listing.
5.  Buyer reviews the product information.
6.  Buyer compares similar products if desired.
7.  Buyer contacts the seller or proceeds towards purchase.

**Done when:**

- Buyers can search by keyword.
- Buyers can filter by category, price, condition and location.
- Buyers can view seller verification status.
- Sold products are not available for new purchases.

### Journey D: Negotiation

1.  Buyer opens a listing.
2.  Buyer sends a message or submits an alternative price offer.
3.  Seller receives a notification.
4.  Seller accepts or rejects the offer.
5.  The agreed price becomes the transaction price.

**Done when:**

- Buyers can submit offers.
- Sellers can accept or reject offers.
- Accepted offers are associated with the correct listing.
- The transaction uses the accepted price.

### Journey E: Purchase and Payment

1.  Buyer selects an available listing.
2.  Buyer begins checkout.
3.  System checks listing availability.
4.  Buyer pays through the approved payment provider.
5.  Provider confirms the payment.
6.  Campus-Market records the payment status.
7.  Seller receives an order notification.
8.  Buyer and seller arrange collection or delivery directly.

**Done when:**

- A purchase cannot proceed for an unavailable listing.
- Payment is recorded only after valid provider confirmation.
- Repeated provider notifications do not create duplicate transactions.
- The buyer receives a clear payment status.
- The seller receives the relevant order notification.

### Journey F: Collection and Payout

1.  Buyer and seller arrange collection.
2.  Buyer receives the product.
3.  Buyer confirms receipt through the platform.
4.  The system records buyer confirmation.
5.  The approved payout process is initiated.
6.  Commission is deducted according to the approved business rules.
7.  Seller receives payout status information.

**Done when:**

- Buyer confirmation is recorded against the correct transaction.
- A transaction cannot trigger duplicate payouts.
- Disputed transactions cannot proceed through normal payout release.
- Seller payout status is visible.

**Open decision:** Define the outcome and timing when a buyer does not
confirm receipt.

### Journey G: Dispute

1.  Buyer reports a problem before confirming receipt.
2.  Transaction is marked as disputed.
3.  Normal payout release is suspended.
4.  Support/Dispute Admin reviews the complaint.
5.  Evidence may be requested from both parties.
6.  An authorised administrator records the resolution.
7.  The system carries out the approved payout or refund outcome.
8.  Both parties receive an update.

**Done when:**

- A dispute prevents normal payout release.
- The dispute is visible to authorised administrators.
- Evidence and administrative actions are recorded.
- The resolution is communicated to both parties.

**Open decision:** Finalise investigation timelines, refund rules and
appeal arrangements.

------------------------------------------------------------------------

# LAYER 3: WHAT

## 3.1 Scope

### MVP Inclusions

- Student registration.
- Student verification.
- Buyer registration.
- Product listings.
- Product discovery.
- Search and filtering.
- Product comparison.
- In-platform messaging.
- Price offers and negotiation.
- Product reservations.
- Platform-facilitated payments.
- Buyer collection confirmation.
- Seller payouts.
- Dispute management.
- In-platform notifications.
- Paid student listing promotions.
- General third-party advertisements.
- Administrative dashboard.

### MVP Exclusions

- Business storefronts.
- Business subscriptions.
- Business catalogues.
- Business marketplace accounts.
- Business payment functionality.
- Native Android and iOS applications.
- Buyer and seller reviews and ratings.
- Platform-operated delivery services.

### Future Phase

Business marketplace functionality may be introduced after the student
marketplace is established.

## 3.2 Features and Functional Requirements

### Feature A: User Registration

**Priority:** Must have.

Users register using phone number, email and password.

A registered individual account can support both buying and selling,
subject to seller verification.

**Done when:**

- Users can register with the required information.
- Duplicate accounts are handled according to approved account rules.
- Users can log in and log out.
- Password recovery works.
- Account role and verification status are recorded.

### Feature B: Student Verification

**Priority:** Must have.

Required information includes:

- Full name.
- Matriculation number.
- Department and faculty.
- Academic status.
- Student ID evidence.

Verification Admin reviews applications.

Verification is renewed once every academic session.

**Done when:**

- Required information is collected.
- Verification Admin can approve or reject an application.
- Applicants receive the decision.
- Verification status and renewal dates are recorded.
- Expired verification restricts new listings.
- Existing transaction records remain accessible.

**Open decision:** Define exact document retention and deletion periods.

### Feature C: Product Listings

**Priority:** Must have.

A listing contains:

- Product name.
- Description.
- Condition.
- Asking price in NGN.
- Category and subcategory.
- One to three photographs.
- Seller information.
- Listing location.
- Availability status.

Product conditions:

- Brand New.
- Like New.
- Good.
- Fair.

Listing statuses:

- Available.
- Reserved.
- Sold.

**Done when:**

- Sellers can create, edit and manage listings.
- Required fields are validated.
- Listings display the correct status.
- Sold listings disappear from public search.
- Relevant transaction and compliance records remain available.

### Feature D: Product Categories

**Priority:** Must have.

Approved main categories:

1.  Phones and Electronics.
2.  Computers and Accessories.
3.  Furniture.
4.  Home and Kitchen.
5.  Fashion and Clothing.
6.  Shoes and Bags.
7.  Books and Educational Materials.
8.  Food and Groceries.
9.  Beauty and Personal Care.
10. Sports and Fitness.
11. Other Products.

Super Admin can manage categories and subcategories.

**Done when:**

- Sellers can select a main category.
- Available subcategories appear correctly.
- Sellers can use an appropriate Other option.
- Super Admin can manage category structures.
- Category changes do not break existing listings.

### Feature E: AI Category Suggestions

**Priority:** Should have.

AI may suggest a category based on product name and description.

The seller retains final control.

**Done when:**

- A category suggestion can be displayed.
- The seller can accept or change it.
- The system does not publish an unconfirmed category.
- The seller can continue if AI is unavailable.
- AI does not make verification, payment or dispute decisions.

### Feature F: Search and Filtering

**Priority:** Must have.

Buyers can search and filter by:

- Keyword.
- Category.
- Subcategory.
- Price range.
- Product condition.
- Location.

**Done when:**

- Search returns matching listings.
- Filters can be combined.
- Sold listings are excluded from purchasable results.
- Buyers can clear filters.

### Feature G: Product Comparison

**Priority:** Should have.

Buyers can compare similar products using:

- Price.
- Condition.
- Description.
- Photographs.
- Seller verification.
- Other available listing details.

**Done when:**

- Buyers can select products for comparison.
- Relevant information is displayed consistently.
- Unavailable products are clearly identified.

### Feature H: Messaging

**Priority:** Must have.

Buyers and sellers can communicate within Campus-Market.

Messaging supports enquiries, negotiation, availability and collection
arrangements.

**Done when:**

- Users can send and receive messages.
- Conversations are associated with the relevant users.
- Users cannot access unrelated private conversations.
- New-message notifications are generated.
- Messages remain available according to the approved retention policy.

### Feature I: Price Offers

**Priority:** Must have.

Buyers can submit alternative offers.

Sellers can accept or reject offers.

**Done when:**

- Offers are linked to the correct listing.
- Sellers can accept or reject an offer.
- An accepted offer records the agreed amount.
- An expired or unavailable listing cannot accept a new offer.

### Feature J: Product Reservations

**Priority:** Must have.

A reservation lasts 24 hours.

If payment is not completed within that period, the reservation expires
and the product becomes available again.

Sellers may cancel a reservation earlier.

**Done when:**

- A listing cannot have conflicting active reservations.
- The 24-hour expiry is enforced.
- Expired reservations restore availability when appropriate.
- Manual cancellation is recorded.
- Interested buyers receive availability notifications according to the
  approved notification policy.

### Feature K: Payments

**Priority:** Must have.

Buyers pay through Campus-Market using the approved payment provider.

The platform must use a legally and operationally appropriate payment
arrangement.

**Done when:**

- A payment is recorded only after valid provider confirmation.
- Duplicate payment notifications are handled safely.
- Failed and pending payments are distinguishable.
- A payment cannot be associated with the wrong order.
- Payment status can be reconciled against provider records.

**Open decisions:**

- Payment provider.
- Fund custody arrangement.
- Payment charges.
- Refund process.
- Payment reconciliation frequency.

### Feature L: Buyer Collection Confirmation

**Priority:** Must have.

Buyer confirms receipt through an in-platform action.

There is no collection code in the approved MVP.

**Done when:**

- Only the relevant buyer can confirm receipt.
- Confirmation is recorded against the correct transaction.
- Duplicate confirmation attempts do not trigger duplicate payout.
- Disputed transactions cannot be confirmed through the normal flow.

**Open decision:** Define the outcome when the buyer does not respond
after collection.

### Feature M: Seller Payout and Commission

**Priority:** Must have.

Campus-Market deducts the approved commission and processes or initiates
the seller payout after buyer confirmation.

**Done when:**

- The agreed transaction price is used.
- The approved commission calculation is applied.
- Payout status is recorded.
- Duplicate payout is prevented.
- Failed payouts are identifiable and can be reviewed.

**Open decisions:**

- Commission percentage.
- Payout provider.
- Payout timing.
- Payout failure handling.

### Feature N: Dispute Management

**Priority:** Must have.

Buyers can report a problem before confirming receipt.

The transaction is suspended from normal payout release while the
dispute is investigated.

**Done when:**

- Buyers can report a problem.
- Disputed transactions are clearly marked.
- Normal payout is suspended.
- Authorised administrators can review the case.
- The final decision is recorded.
- Both parties receive the outcome.

### Feature O: Notifications

**Priority:** Must have.

In-platform notifications are required.

Notification events include:

- New messages.
- Purchase orders.
- Payment confirmation.
- Price offers and responses.
- Reservation updates.
- Collection confirmation.
- Seller payout updates.
- Dispute updates.

Users may control non-essential notifications. Critical transaction and
security notifications remain enabled.

**Open decision:** Confirm whether email notifications are also included
in the MVP.

### Feature P: Paid Student Listing Promotions

**Priority:** Should have.

Student sellers can pay for additional visibility.

Promoted listings must be clearly labelled.

**Done when:**

- A seller can select an available promotion.
- The promotion is visibly labelled.
- The promotion fee is recorded.
- Promoted listings remain subject to relevance and moderation rules.

**Open decisions:** Promotion pricing, duration, refund rules and
payment handling.

### Feature Q: General Third-Party Advertising

**Priority:** Should have.

General third-party advertisements may appear in designated spaces,
including homepage banners and relevant promotional sections.

Advertisements must be distinguishable from ordinary product listings.

They must not obstruct search, checkout or other essential user
journeys.

**Done when:**

- Advertisements are displayed only in designated spaces.
- Advertisements are visually distinguishable.
- Administrators can manage advertisements.
- Advertisements do not block essential marketplace actions.

**Open decisions:** Advertiser onboarding, content approval, pricing,
billing and prohibited advertisement categories.

### Feature R: Administrative Dashboard

**Priority:** Must have.

The dashboard supports:

- User management.
- Student verification.
- Listing moderation.
- Transaction monitoring.
- Dispute management.
- Category management.
- Advertisement management.
- Promoted listing oversight.

Administrator roles:

1.  Super Admin.
2.  Verification Admin.
3.  Support/Dispute Admin.
4.  Content Admin.

**Done when:**

- Administrators can access only authorised functions.
- Verification Admin can manage student verification.
- Support/Dispute Admin can manage disputes.
- Content Admin can manage listings, categories and advertisements.
- Super Admin can manage system-wide administration.
- Sensitive administrative actions are recorded.

### Feature S: Listing Moderation

**Priority:** Must have.

Listings may publish immediately after required fields and automated
checks are completed.

Administrators can review, flag, hide or remove inappropriate or
suspicious listings.

**Done when:**

- Listings are checked for required information.
- Administrators can flag and remove listings.
- Moderation actions are recorded.
- Affected users receive an appropriate notification.
- The platform has a documented prohibited-listing policy.

### Feature T: Transaction Records and Reporting

**Priority:** Must have.

The platform maintains transaction records and supports reporting
against the primary success target.

**Done when:**

- Every transaction has a unique record.
- Transaction status changes are recorded.
- Cancelled, refunded, disputed and successful transactions can be
  distinguished.
- The system can report the number of successful transactions within a
  selected period.
- Administrative access to transaction records is controlled.

## 3.3 AI Behaviour Rules

AI is limited to approved category-suggestion responsibilities.

AI must:

- Present suggestions as suggestions.
- Allow users to override suggestions.
- Avoid presenting uncertain classifications as confirmed facts.
- Fall back to manual selection when unavailable.
- Avoid independent student verification decisions.
- Avoid financial decisions.
- Avoid dispute decisions.
- Avoid releasing seller funds.

AI must not be given access to sensitive student documents or private
conversations for unrelated purposes.

## 3.4 Screens and User Flows

### Public and Buyer Screens

- Landing page.
- Registration.
- Login.
- Product homepage.
- Search results.
- Category page.
- Product details.
- Product comparison.
- Messaging.
- Checkout.
- Payment status.
- Order details.
- Collection confirmation.
- Dispute reporting.
- Notifications.
- Account settings.

### Seller Screens

- Seller onboarding.
- Student verification.
- Verification status.
- Seller dashboard.
- Create listing.
- Edit listing.
- Listing management.
- Offers.
- Messages.
- Reservations.
- Orders.
- Payout information.
- Promotion management.

### Administrative Screens

- Admin login.
- Admin dashboard.
- User management.
- Student verification.
- Listing moderation.
- Transaction monitoring.
- Dispute management.
- Category management.
- Advertisement management.
- Administrative activity records.

------------------------------------------------------------------------

# LAYER 4: HOW

## 4.1 Quality Rules

### Performance

**Recommended:**

- Search results should load efficiently on mobile connections.
- Product previews should use compressed images.
- Full-size photographs should not be loaded unnecessarily.
- Pages should remain usable on inexpensive Android smartphones.

**Open decision:** Approve measurable loading-time targets after
technical evaluation.

### Network Reliability

**Recommended:**

- Preserve listing form information where practical.
- Provide clear pending, successful and failed states.
- Allow interrupted uploads to be retried.
- Prevent accidental duplicate payment attempts.
- Avoid treating a missing response as proof that an action failed.

### Security

The platform must protect:

- User accounts.
- Passwords.
- Student verification information.
- Private messages.
- Payment records.
- Transaction records.
- Administrative access.

**Recommended:**

- Use secure password storage.
- Apply role-based access control.
- Protect administrative accounts.
- Record sensitive administrator actions.
- Restrict verification-document access.

### Privacy

The platform must define:

- Data collected.
- Purpose of collection.
- Access permissions.
- Retention periods.
- Deletion procedures.
- User privacy rights.

Verification documents must not be publicly accessible.

### Accessibility and Usability

The interface should:

- Use plain language.
- Work on mobile and desktop.
- Avoid unnecessarily complicated forms.
- Make important actions clear.
- Display understandable error messages.
- Support students with limited data and unstable connections.

### Reliability

Transaction records must remain consistent across:

- Buyer payment.
- Order creation.
- Collection confirmation.
- Dispute status.
- Seller payout.
- Commission records.

## 4.2 Implementation Technology Ownership

The application technology stack and coding-agent implementation
conventions are maintained in the project’s `AGENTS.md` file. That file
is the authoritative source for approved development technologies and
agent operating rules; this PRD does not independently select or
duplicate those choices.

Product requirements remain authoritative in this PRD. Technical
implementation must satisfy those requirements without changing product
scope or business rules.

The following product-facing or operational dependencies remain
unresolved and must be approved before the relevant functionality is
implemented:

- Licensed payment provider and lawful fund-flow arrangement.
- Refund, reconciliation and payout operating rules.
- Whether email notifications supplement required in-platform
  notifications.
- Verification-data retention and deletion policy.
- Promotion and advertising commercial terms.

Implementation restrictions and deferred infrastructure are governed by
`AGENTS.md`; this PRD does not restate those technical controls.

## 4.3 Context Files and Documentation References

Before development, establish a central project documentation repository
containing:

1.  Approved PRD.
2.  Product discovery decisions.
3.  UX research.
4.  User flows.
5.  Screen designs.
6.  Design system.
7.  Payment provider documentation.
8.  Privacy policy.
9.  Terms of service.
10. Prohibited products and advertising policy.
11. Administrator permission matrix.
12. Technical architecture.
13. Testing documentation.

------------------------------------------------------------------------

# LAYER 5: WHEN AND WHAT IF

## 5.1 Risks and Assumptions

### Product Risks

- Students may prefer existing WhatsApp habits.
- The marketplace may struggle to attract enough sellers and buyers.
- Sellers may list products but fail to respond to enquiries.
- Buyers may hesitate to pay through an unfamiliar platform.

### Technical Risks

- Payment provider interruptions.
- Unstable internet connections.
- Image storage costs.
- Duplicate payment notifications.
- Failed payout processing.
- Unauthorised access to user information.

### Operational Risks

- Delayed verification.
- Slow dispute resolution.
- Inappropriate listings.
- Advertising abuse.
- Insufficient administrative capacity.

### Assumptions

- ABU students have a meaningful need for an organised marketplace.
- Students will value verified sellers and platform-facilitated
  transactions.
- The university community provides sufficient initial marketplace
  activity.

These assumptions should be validated through user research and early
product usage.

## 5.2 Edge Cases

The system must account for:

### Registration and Verification

- Duplicate registration.
- Incorrect matriculation number.
- Missing documents.
- Rejected verification.
- Expired verification.
- Newly admitted student applications.
- Verification administrator mistakes.

### Listings

- Missing required fields.
- Invalid photographs.
- Interrupted image uploads.
- Duplicate listings.
- Seller editing a reserved listing.
- Seller deleting an item with an active transaction.
- Inappropriate listings.

### Reservations

- Two buyers attempting to reserve the same item.
- Reservation expiry.
- Seller cancellation.
- Payment arriving after reservation expiry.
- Buyer abandoning checkout.

### Payments

- Payment failure.
- Payment pending.
- Payment deducted but confirmation delayed.
- Duplicate provider notifications.
- Incorrect transaction reference.
- Payment provider interruption.

### Collection and Payout

- Buyer does not confirm receipt.
- Buyer reports a problem.
- Seller disputes a complaint.
- Payout fails.
- Payout is attempted more than once.
- Payment is reversed after an order is recorded.

### Administration

- Administrator attempts an unauthorised action.
- Incorrect verification decision.
- Accidental listing removal.
- Dispute assigned to the wrong administrator.
- Administrator account compromise.

## 5.3 Open Questions

The following decisions must be resolved before the relevant
functionality is built.

| ID    | Question                                                                  | Importance |
|-------|---------------------------------------------------------------------------|------------|
| OQ-01 | Which licensed payment provider will Campus-Market use?                   | Critical   |
| OQ-02 | What legal arrangement will govern custody and release of customer funds? | Critical   |
| OQ-03 | What happens when a buyer does not confirm receipt?                       | Critical   |
| OQ-04 | What are the dispute investigation and resolution timelines?              | Critical   |
| OQ-05 | What are the refund rules?                                                | Critical   |
| OQ-06 | What student verification documents are accepted?                         | High       |
| OQ-07 | How long are verification documents retained?                             | Critical   |
| OQ-08 | Are notifications in-platform only or in-platform plus email?             | High       |
| OQ-09 | What is the transaction commission percentage?                            | High       |
| OQ-10 | What are the promotion prices and durations?                              | Medium     |
| OQ-11 | How are third-party advertisers approved and billed?                      | High       |
| OQ-12 | What age and eligibility policies apply to buyers and sellers?            | High       |
| OQ-13 | What products and advertisements are prohibited?                          | High       |
| OQ-14 | What are the measurable performance targets?                              | High       |

------------------------------------------------------------------------

## FUTURE PHASE: BUSINESS MARKETPLACE

Business marketplace functionality is not part of the MVP.

Future functionality may include:

- Business accounts.
- Business verification.
- Business storefronts.
- Business catalogues.
- Business subscriptions.
- Business discovery.
- Business enquiries.
- Optional business payments.

The previously discussed business payment model remains a future-phase
consideration: no seller commission, immediate payment reflection and a
standard transaction fee.

It must not be implemented as part of the student-only MVP.

------------------------------------------------------------------------

------------------------------------------------------------------------

## Document Readiness

V1.1 remains a harmonised working draft and is not build-ready. Resolve
the critical open decisions in Section 5.3 and validate the relevant
acceptance criteria before implementing affected product capabilities.
