# User Acceptance Testing (UAT) Plan & Sign-Off

## 1. UAT Objectives & Scope
The objective of User Acceptance Testing (UAT) for the ShopEase v2.1 release is to validate end-to-end business workflows from the perspective of real users and internal stakeholders. UAT ensures the software meets business requirements and is operationally ready for the production launch.
- **In Scope**: E-commerce purchasing flows, vendor product management, admin order exports.
- **Out of Scope**: backend load testing, deep negative boundary testing (covered in QA phase).

## 2. Participants & Roles
- **UAT Manager**: Talha Khan (Coordinates sessions, triages feedback)
- **Business Stakeholder / End User**: Jane Doe (Validates customer experience)
- **Platform Manager**: John Smith (Validates Admin/Vendor dashboards)

## 3. UAT Test Scenarios (End-to-End Journeys)
Business users will execute the following real-world journeys:
1. **SCN-01 (New User Acquisition)**: Register a new account, verify email, and log in successfully.
2. **SCN-02 (Discovery & Cart)**: Search for a laptop, filter by "Electronics", and add it to the cart.
3. **SCN-03 (Standard Checkout)**: Complete checkout as a logged-in user with a saved address and test credit card.
4. **SCN-04 (Guest Checkout)**: Complete checkout without registering an account.
5. **SCN-05 (Promotional Campaign)**: Apply "SUMMER20" during checkout to secure a 20% discount.
6. **SCN-06 (Order Tracking)**: Navigate to 'My Orders' and verify the status of a newly placed order shows "Processing".
7. **SCN-07 (Failed Payment)**: Attempt to purchase an item with an expired/declined credit card and verify the error messaging is polite and clear.
8. **SCN-08 (Vendor Onboarding)**: Log in as a Vendor and publish a new product with 3 image uploads.
9. **SCN-09 (Admin Fulfillment)**: Log in as Super Admin, locate an order, export the CSV roster, and mark the order as "Shipped".
10. **SCN-10 (Customer Support Request)**: Fill out the 'Contact Us' form requesting a refund and verify the auto-responder email.

## 4. Acceptance Criteria
The v2.1 release will be designated as "Accepted" when:
- All 10 designated UAT Scenarios are executed.
- 100% of "Showstopper" or "Critical" issues reported during UAT are remediated.
- The Business Stakeholders formally sign off on the release candidate.

## 5. UAT Schedule
- **UAT Kickoff & Environment Provisioning**: Jan 12, 2026
- **Stakeholder Testing Period**: Jan 13 - Jan 14, 2026
- **Issue Remediation (Dev/QA)**: Jan 15, 2026
- **Final Sign-Off**: Jan 16, 2026

## 6. Issue Logging Process
During UAT, participants will log issues using a simplified Google Form (integrated into Jira). 
Participants must provide:
- Scenario ID being tested.
- What happened vs. What was expected.
- A screenshot (if possible).
The QA Manager (Talha Khan) will triage all submissions daily.

---

## 7. Formal Sign-Off form

**Project**: ShopEase v2.1 Release  
**Phase**: User Acceptance Testing  

By signing below, the undersigned acknowledge that UAT has been executed according to the plan. All critical defects have been resolved or deferred with agreement. The software is hereby authorized for deployment to Production.

**Quality Assurance Lead:**  
Name: `________________________`  
Signature: `___________________`  
Date: `________________________`  

**Product / Business Owner:**  
Name: `________________________`  
Signature: `___________________`  
Date: `________________________`
