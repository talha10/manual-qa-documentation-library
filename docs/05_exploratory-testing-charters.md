# Exploratory Testing Charters — ShopEase v2.1

## Overview
Exploratory Testing Charters guide unscripted, session-based testing. They empower testers to organically investigate the platform, focusing on areas with high complexity or prone to unforeseen edge cases.

---

### Charter 01: Payment Gateway Edge Cases
- **Mission**: Explore the boundaries and failure states of the Stripe integration.
- **Target Area**: Checkout Payment Step
- **Time Box**: 60 minutes
- **Tester Notes Format**: Risk → Test Idea → Execution → Finding
- **Risks/Concerns**: Interrupted network during processing, rapid double-clicks on 'Pay Now', injecting script tags into the Cardholder Name field.
- **Session Findings**: *[To be completed by tester post-session]*

### Charter 02: Mobile Browser Responsiveness
- **Mission**: Identify UI clipping, overflow, and touch-target friction on smaller screens.
- **Target Area**: Global UI (Nav, Product Grid, Cart Modal)
- **Time Box**: 45 minutes
- **Tester Notes Format**: Screen Size → Element → Action → Bug Observation
- **Risks/Concerns**: Hamburger menu not collapsing, "Add to Cart" button rendered off-screen on iPhone SE, keyboard overlay hiding checkout inputs.
- **Session Findings**: *[To be completed by tester post-session]*

### Charter 03: Search Performance Under Rapid Load
- **Mission**: Evaluate the responsiveness of the Elasticsearch catalog under rapid, malformed, or extensive query chains.
- **Target Area**: Header Search Component
- **Time Box**: 45 minutes
- **Tester Notes Format**: Query String → Expected Behavior → Actual Delay/Result
- **Risks/Concerns**: Typing faster than the debounce limit, pasting 5MB of text, searching SQL keywords (e.g., `DROP TABLE`, `null`), rapid filter toggling.
- **Session Findings**: *[To be completed by tester post-session]*

### Charter 04: Vendor Role Privileges & Escalation
- **Mission**: Validate that a Vendor account cannot access Super Admin features or other Vendors' data.
- **Target Area**: Admin Dashboard / Access Control
- **Time Box**: 60 minutes
- **Tester Notes Format**: Role Attempted → URL/Endpoint → Result (Blocked vs Permitted)
- **Risks/Concerns**: Forced URL browsing (e.g., changing `/vendor/id/1` to `/vendor/id/2`), attempting to change product prices, viewing platform total revenue.
- **Session Findings**: *[To be completed by tester post-session]*

### Charter 05: WCAG Accessibility (A11y) Check
- **Mission**: Audit critical paths for keyboard navigability and basic screen reader compatibility.
- **Target Area**: Login, Catalog Navigation, Checkout
- **Time Box**: 60 minutes
- **Tester Notes Format**: Flow → Constraint (Keyboard/VoiceOver) → Barrier Found
- **Risks/Concerns**: Missing `aria-labels` on cart icons, focus traps failing in modals, poor color contrast on sale text.
- **Session Findings**: *[To be completed by tester post-session]*

### Charter 06: Third-Party API Degradation Simulation
- **Mission**: Assess how ShopEase behaves if SendGrid (Emails) or AWS S3 (Images) are down.
- **Target Area**: Integrations / Global Load
- **Time Box**: 30 minutes
- **Tester Notes Format**: Service Disabled → Trigger Action → System Response
- **Risks/Concerns**: Unhandled promises crashing the node server if email fails to send during checkout, empty image frames breaking CSS grids.
- **Session Findings**: *[To be completed by tester post-session]*

### Charter 07: Form Data Validation & Injection
- **Mission**: Attempt to bypass frontend validation using developer tools and malformed payloads.
- **Target Area**: Registration, User Profile, Review Submission
- **Time Box**: 45 minutes
- **Tester Notes Format**: Field → Attack Payload → Backend Response
- **Risks/Concerns**: XSS via product reviews (`<script>alert(1)</script>`), bypassing max-length on address fields, uploading `.exe` files as profile avatars.
- **Session Findings**: *[To be completed by tester post-session]*

### Charter 08: Error Message Quality & Empathy
- **Mission**: Trigger deliberate errors across the app and evaluate the resulting user feedback.
- **Target Area**: System-wide (404s, Validation, Timeouts)
- **Time Box**: 45 minutes
- **Tester Notes Format**: Error State Triggered → Message Displayed → Critique/Recommendation
- **Risks/Concerns**: Exposing raw database stack traces to users, confusing "Internal Error 500" jargon instead of actionable recovery steps.
- **Session Findings**: *[To be completed by tester post-session]*
