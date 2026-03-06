# Requirements Analysis & Testability Review — Sprint 15

## Overview
This document logs the QA analysis of upcoming features scheduled for Sprint 15. The goal is to evaluate requirements for testability, identify ambiguities, and collaborate with the Product Manager to establish clear Acceptance Criteria prior to development.

---

## Feature 1: Refer-a-Friend Program

### Original User Story
*As a registered user, I want to invite my friends via email so we both receive a $10 credit when they make their first purchase.*

### Acceptance Criteria Review
- **Gap**: What happens if the friend's purchase is returned/refunded?
- **Gap**: Is there a limit to how many friends can be invited?
- **Gap**: Does the $10 credit expire?
- **Gap**: Can the $10 be applied to shipping/taxes, or only subtotal?

### Testability Assessment
- **Status**: **Moderate Risk** (Requires clarification before testing).
- Mocking friend purchases requires generating two distinct sessions simultaneously.

### Recommended Clarifications (For Product Owner)
1. "Should we implement a debounce limit on the 'Send Invite' email button to prevent spam?"
2. "If the referred friend uses a separate Promo Code on their first order, do they still get the $10 credit, or are discounts mutually exclusive?"

### Suggested Test Types
Boundary testing (max referrals), Negative testing (self-referral with same IP/Card), Functional API testing on the credit balance ledger.

---

## Feature 2: Product Wishlist

### Original User Story
*As a guest or logged-in user, I want to save items to a Wishlist so I can buy them later.*

### Acceptance Criteria Review
- **Gap**: How is a guest's wishlist persisted? (Cookies vs LocalStorage).
- **Ambiguity**: Does the Wishlist merge with the account if the user eventually registers?
- **Ambiguity**: What happens if a wishlisted item goes out of stock or price changes?

### Testability Assessment
- **Status**: **Ready for Dev (with minor modifications)**.
- LocalStorage boundary testing required across browsers.

### Risk Assessment & Edge Cases
- **Risk**: A user adds 1,000 items to the Wishlist, causing a massive payload retrieval which crashes the frontend state.
- **Edge Case**: Vendor deletes the product entirely. Does the wishlist item disappear gracefully or show a broken link?

---

## Feature 3: Verified Product Reviews

### Original User Story
*Users can leave a 1-5 star review with text on products they have bought.*

### Acceptance Criteria Review
- **Gap**: Is media upload (images) supported in v1?
- **Gap**: Can a user edit their review after 30 days?

### Recommended Clarifications
1. "Define the profanity filter list. Should the platform auto-reject profanity or send it to a manual admin queue?"

### Suggested Test Types
Exploratory testing (XSS injection in text area), UI/UX bounds (extremely long strings), SQL Injection.
