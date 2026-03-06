# Requirements Traceability Matrix (RTM) — ShopEase v2.1

## Introduction
The Requirements Traceability Matrix (RTM) ensures 100% test coverage by linking business requirements, technical specifications, and end-user stories directly to their corresponding test execution sets. This document tracks requirements logic against manual and automated verifications for the ShopEase v2.1 Release.

## RTM Overview Report
- **Total Requirements**: 25
- **Mapped Test Cases**: 32
- **Test Coverage**: 100%
- **Status Summary**: 24 PASS / 1 FAIL

---

## Traceability Matrix

| Req_ID | Requirement Description | Priority | Test Case IDs | Test Status | Coverage % |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **REQ-AUTH-001** | System must allow new users to register an account using first name, last name, email, and password. | High | TC-001, TC-004 | PASS | 100% |
| **REQ-AUTH-002** | System must strictly prevent registration with an existing email address. | High | TC-002 | PASS | 100% |
| **REQ-AUTH-003** | Passwords must enforce complexity (>=8 chars, 1 uppercase, 1 special char). | Medium | TC-003 | PASS | 100% |
| **REQ-AUTH-004** | Users must be able to authenticate with correct valid credentials. | High | TC-005 | PASS | 100% |
| **REQ-AUTH-005** | System must reject invalid login attempts and display an appropriate error. | High | TC-006 | PASS | 100% |
| **REQ-AUTH-006** | The account must be automatically locked out for 15 minutes after 5 consecutive failed attempts. | Medium | TC-007 | PASS | 100% |
| **REQ-AUTH-007** | A 'Remember Me' feature must preserve user sessions across browser closures. | Low | TC-008 | PASS | 100% |
| **REQ-AUTH-008** | Users must be able to securely destroy their session via a Logout button. | High | TC-009 | PASS | 100% |
| **REQ-CAT-001** | The global search bar must return exact or partial keyword matches from the product database. | High | TC-010 | PASS | 100% |
| **REQ-CAT-002** | The search system must handle 0-match (empty) results gracefully with user feedback. | Low | TC-011 | PASS | 100% |
| **REQ-CAT-003** | Users must be able to filter search results by defined categories (e.g., Electronics, Fashion). | Medium | TC-012 | PASS | 100% |
| **REQ-CAT-004** | Users must be able to filter search results by numerical price ranges (e.g., $50-$100). | Medium | TC-013 | FAIL (Bug-009) | 100% |
| **REQ-CAT-005** | The product catalog grid must support logical sorting directives ('Price: Low to High'). | Medium | TC-014 | PASS | 100% |
| **REQ-CRT-001** | An authenticated or guest user must be able to add single/multiple items to a digital shopping cart. | High | TC-015, TC-016 | PASS | 100% |
| **REQ-CRT-002** | The cart subtotal must recalculate dynamically when a user updates an item's quantity. | High | TC-017 | PASS | 100% |
| **REQ-CRT-003** | The cart logic must prevent adding quantities that exceed the vendor's available warehouse stock. | Medium | TC-018 | PASS | 100% |
| **REQ-CRT-004** | Users must be able to remove specific line items or empty the cart entirely. | Medium | TC-019, TC-020 | PASS | 100% |
| **REQ-CHK-001** | The checkout pipeline must support unauthenticated "Guest Checkout" flows without forced login. | High | TC-021 | PASS | 100% |
| **REQ-CHK-002** | Shipping rates must dynamically recalculate based on zip codes and selected delivery tiers. | High | TC-022 | PASS | 100% |
| **REQ-CHK-003** | The payment gateway must successfully capture funds using a valid Stripe testing mechanism. | Critical | TC-023 | PASS | 100% |
| **REQ-CHK-004** | The system must gracefully handle, reject, and inform users of declined or fraudulent credit cards. | Critical | TC-024 | PASS | 100% |
| **REQ-CHK-005** | The checkout total must calculate properly when applying valid promotional discount codes. | Medium | TC-025, TC-026, TC-027 | FAIL (Bug-007) | 100% |
| **REQ-ORD-001** | Logged-in users must be able to view their complete historical purchase records. | Medium | TC-028, TC-029 | PASS | 100% |
| **REQ-ADM-001** | A vendor role account must be able to publish new active product listings to the public catalog. | High | TC-030 | PASS | 100% |
| **REQ-ADM-002** | Super Admins must be able to lock/deactivate disruptive customer profiles and export transactional data. | Medium | TC-031, TC-032 | PASS | 100% |
