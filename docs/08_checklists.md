# Operational QA Checklists — ShopEase v2.1

## 1. Smoke Test Checklist (Critical Paths)
- [ ] Staging environment loads within 3 seconds.
- [ ] Login page authenticates existing test user.
- [ ] Home page featured products carousel renders images.
- [ ] Search bar returns results for known product "Keyboard".
- [ ] Global navigation links correctly route without 404s.
- [ ] User can add 1 product to the shopping cart.
- [ ] Cart icon counter updates to "1".
- [ ] User can navigate to checkout step 1.
- [ ] User can process a test Visa card payment.
- [ ] Order confirmation page displays an Order ID.
- [ ] Order confirmation email arrives in test inbox.
- [ ] Admin dashboard login is successful.
- [ ] Admin can view the newly created order.
- [ ] User profile page renders without crashing.
- [ ] Site header and footer render consistently on all pages.

## 2. Regression Test Checklist (Major Features)
- [ ] Execute User Registration tests (valid, existing email).
- [ ] Execute password reset and forgot password flow.
- [ ] Execute complex catalog filtering (Categories + Price).
- [ ] Execute catalog sorting directives.
- [ ] Verify cart operations (update qty, remove item, max limit).
- [ ] Verify guest checkout end-to-end.
- [ ] Verify authenticated checkout end-to-end.
- [ ] Apply valid and invalid promo codes.
- [ ] Check shipping rate dynamic calculations.
- [ ] Process Visa, Mastercard, and Amex test payments.
- [ ] Process intentional card declines (insufficient funds, blocked).
- [ ] Verify user 'My Orders' history accurately displays past data.
- [ ] Verify 'Order Details' invoice prints correctly.
- [ ] Verify Vendor can add a new product with images.
- [ ] Verify Vendor can edit product stock levels.
- [ ] Verify Super Admin can view all users.
- [ ] Verify Super Admin can deactivate a user account.
- [ ] Verify Super Admin CSV Export functionality.
- [ ] Verify Product Review form accepts valid input.
- [ ] Verify product rating average recalculates properly.
- [ ] Validate Contact Us form submission.
- [ ] Test Wishlist add/remove functionality.
- [ ] Validate multi-language toggle (if implemented).
- [ ] Check newsletter subscription component.
- [ ] Verify correct SEO meta tags structure.

## 3. UI/UX Review Checklist
- [ ] Color contrast meets WCAG AA standards.
- [ ] Buttons have obvious hover, active, and focus states.
- [ ] Modals can be closed by clicking the background overlay.
- [ ] Modals can be closed by pressing the 'Escape' key.
- [ ] Form fields provide inline real-time validation feedback.
- [ ] Error messages use polite, actionable language.
- [ ] Icons across the platform are from a consistent library.
- [ ] Font hierarchy (H1 -> H6) is strictly maintained.
- [ ] Tables do not break horizontal layout on small screens.
- [ ] Loading spinners appear during API wait times >500ms.
- [ ] Tooltips disappear when moving the mouse away.
- [ ] Empty states (empty cart, no orders) look designed, not broken.
- [ ] Images do not appear fuzzy or skewed.
- [ ] Toast notifications vanish automatically after 3-5 seconds.
- [ ] Links that take users off-site open in new tabs (`_blank`).
- [ ] Main navigation transitions smoothly.
- [ ] Breadcrumbs are present on deep catalog pages.
- [ ] The primary Call to Action (CTA) on a page is distinct.
- [ ] Keyboard focus rings are visible on all interactive elements.
- [ ] Layout behaves consistently scaling down to 320px width.

## 4. Cross-Browser Testing Checklist
- Desktop Windows:
  - [ ] Google Chrome (Latest)
  - [ ] Mozilla Firefox (Latest)
  - [ ] Microsoft Edge (Latest)
- Desktop macOS:
  - [ ] Safari (Latest)
  - [ ] Chrome (Latest)
- Mobile / Tablet:
  - [ ] iOS Safari (iPhone series)
  - [ ] iOS Safari (iPad series)
  - [ ] Android Chrome (Samsung Galaxy/Pixel)
  - [ ] Android Firefox 

## 5. Release Readiness Checklist (Pre-Deployment)
- [ ] Staging Smoke tests 100% Passed.
- [ ] Regression suite executed with >95% Pass rate.
- [ ] Zero Critical/High severity bugs pending resolution.
- [ ] Known lower-severity bugs are documented and accepted.
- [ ] Test Data is thoroughly mocked and approved.
- [ ] UAT formally signed off by internal business owners.
- [ ] Production configuration files verified by DevOps.
- [ ] Final 'Test Summary Report' circulated to stakeholders.
- [ ] Development team code freeze is strictly enforced.
- [ ] Rollback plan documented and ready in case of critical failure.
- [ ] Feature Flags correctly toggled for the release phase.
- [ ] Third-party API quotas reviewed to prevent rate-limiting upon launch.
- [ ] SSL certificates active and verified against production domain.
- [ ] Content (Legal, Terms, Privacy) verified by marketing/legal team.
- [ ] Automated monitoring (Datadog/Sentry) alerts configured.
- [ ] Security scan / SAST tool reports cleared by InfoSec.
- [ ] Database backup taken immediately preceding rollout window.
- [ ] Launch window communicated to customer support reps.
- [ ] Load testing SLAs validated against expected traffic spikes.
- [ ] "Go/No-Go" final decision meeting completed.

## 6. API Sanity Checklist
Using Postman/Newman or automated script:
- [ ] `GET /api/v1/health` returns `200 OK` and `{ status: "up" }`.
- [ ] `POST /api/v1/auth/login` returns a valid JWT.
- [ ] `GET /api/v1/products` returns a 10-item default pagination array.
- [ ] `POST /api/v1/cart` responds in <500ms.
- [ ] `GET /api/v1/user/profile` correctly blocks requests lacking the Bearer token (`401 Unauthorized`).
- [ ] `POST /api/v1/checkout` accurately validates missing schema payloads.
- [ ] `DELETE /api/v1/admin/users/:id` enforces admin role-checking (`403 Forbidden`).
- [ ] APIs correctly specify `application/json` in Content-Type response headers.
- [ ] Cross-Origin Resource Sharing (CORS) policies are properly restricted.
- [ ] Error responses follow a standard `{ error: { code, message } }` JSON structure.
