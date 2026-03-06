# QA Test Execution Report — Sprint 14

## 1. Sprint Summary
- **Project**: ShopEase E-Commerce Platform
- **Sprint Name**: Sprint 14 (Checkout & Fulfillment Polish)
- **Start Date**: Dec 01, 2025
- **End Date**: Dec 14, 2025
- **QA Lead**: Talha Khan

## 2. Test Execution Summary
| Metric | Count | Percentage |
| :--- | :--- | :--- |
| **Total Test Cases Planned** | 85 | 100% |
| **Test Cases Executed** | 85 | 100% |
| **Test Cases Passed** | 78 | 91.7% |
| **Test Cases Failed** | 4 | 4.7% |
| **Test Cases Blocked** | 2 | 2.3% |
| **Test Cases Not Run** | 1 | 1.1% |

## 3. Defect Summary
*Total Defects Raised during Sprint 14: 15*

| Severity | Raised | Fixed | Open at Sprint End |
| :--- | :--- | :--- | :--- |
| **Critical** | 2 | 2 | 0 |
| **High** | 5 | 4 | 1 |
| **Medium** | 6 | 4 | 2 |
| **Low** | 2 | 0 | 2 |

## 4. Test Coverage by Module (Sprint Scope)
- **Checkout Flow**: 100% Executed (0 Critical bugs remaining)
- **Vendor Admin Panel**: 100% Executed (1 Blocked case due to missing API)
- **Product Reviews**: 100% Executed (1 High bug remaining)
- **User Profile**: 100% Executed (All passed)

## 5. Key Findings and Risks
- **Positive Area**: The integration with Stripe's new SDK was flawless; zero regressions were found in standard credit card processing.
- **Risk Area**: Sending order confirmation emails via SendGrid is occasionally dropping requests if the payload is missing optional line-item graphics. The team implemented a temporary fail-safe, but a backend architectural fix is needed in Sprint 15.
- **Blocker Encountered**: TC-44 and TC-45 (Vendor CSV Import) were blocked for 3 days due to a permissions issue on the AWS S3 staging bucket. This compressed the testing timeline window.

## 6. Defects Raised This Sprint
- **[BUG-001]** Stripe Payment Gateway Times Out on Large Orders *(Fixed)*
- **[BUG-002]** Cart Total Miscalculated on Guest Checkout *(Deferred)*
- **[BUG-008]** Order Confirmation Email Not Sent *(Fixed)*
- **[BUG-011]** Review Form Accepts Empty Submissions *(Open)*
- *(See Jira board for full list of minor defects)*

## 7. Recommendation: GO / NO-GO
**Verdict: GO (Conditional)**

The Sprint 14 release candidate is stable. Critical business flows function as expected. The open bugs (Empty Review Validation, Guest Cart UI glitch) do not block core revenue-generating paths and have been approved by the Product Owner to be hot-fixed post-deployment.

## 8. Sign-Off
- **QA Lead**: Talha Khan *(Approved: Dec 14, 2025)*
- **Product Manager**: Jane Doe *(Approved: Dec 14, 2025)*
