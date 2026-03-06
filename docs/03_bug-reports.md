# Bug Reports — ShopEase v2.1

## Overview
This document logs 15 defects identified during the testing phase of the ShopEase v2.1 Release. All bugs follow a standard reporting format with clear reproduction steps, environment details, and severity assignments.

---

### BUG-001: Stripe Payment Gateway Times Out on Large Orders
- **Severity**: Critical | **Priority**: P1 | **Module**: Checkout / Payments
- **Environment**: macOS 13, Chrome 120, Staging
- **Reporter**: Talha Khan | **Date**: Jan 04, 2026
- **Steps to Reproduce**:
  1. Login and add >50 distinct items to the cart.
  2. Navigate to Checkout.
  3. Enter valid test credit card details and click 'Pay Now'.
- **Expected Result**: Payment processes within 5 seconds; order confirmation appears.
- **Actual Result**: Spinner loads endlessly (timeout after 30s), UI freezes, but Stripe backend captures the charge.
- **Attachments**: `Network_Timeout_Trace.har`, `Screenshot_BUG001.png`
- **Root Cause**: Backend payload processing for large line-item arrays exceeds gateway API timeout limits.
- **Status**: Open

### BUG-002: Cart Total Miscalculated on Guest Checkout
- **Severity**: Critical | **Priority**: P1 | **Module**: Cart
- **Environment**: Windows 11, Edge 119, Staging
- **Reporter**: Talha Khan | **Date**: Jan 04, 2026
- **Steps to Reproduce**:
  1. Browse as a guest (not logged in).
  2. Add Item A ($100) and Item B ($50) to the cart.
  3. View the cart.
- **Expected Result**: Subtotal displays $150.00.
- **Actual Result**: Subtotal displays $100.00 (fails to aggregate second item).
- **Attachments**: `Guest_Cart_Total_Bug.mp4`
- **Root Cause**: Session storage array mapping error in the `CartContext.js` reducer for unauthenticated users.
- **Status**: In Progress

### BUG-003: Broken Product Image on 'Featured' Carousel
- **Severity**: Medium | **Priority**: P3 | **Module**: Home Page / UI
- **Environment**: iOS 16, Safari Mobile
- **Reporter**: Talha Khan | **Date**: Jan 05, 2026
- **Steps to Reproduce**:
  1. Open the ShopEase home page on an iPhone.
  2. Swipe to the third item in the 'Featured Products' carousel.
- **Expected Result**: High-resolution product image loads successfully.
- **Actual Result**: Broken image icon is displayed with the alt text "Mechanical Keyboard".
- **Attachments**: `iOS_Broken_Carousel_Img.png`
- **Root Cause**: CDN URL string lacks the `https://` protocol prefix for that specific product ID in the database.
- **Status**: Fixed

### BUG-004: Login Session Expiry Too Short (5 minutes)
- **Severity**: High | **Priority**: P2 | **Module**: Authentication
- **Environment**: All Browsers
- **Reporter**: Talha Khan | **Date**: Jan 05, 2026
- **Steps to Reproduce**:
  1. Log in to a customer account.
  2. Leave the browser tab idle for 6 minutes.
  3. Attempt to navigate to the 'Order History' page.
- **Expected Result**: User session persists (standard SLA is 2 hours of inactivity).
- **Actual Result**: User is abruptly redirected to the login page with a "Session Expired" error.
- **Attachments**: None
- **Root Cause**: JWT token expiration mistakenly configured to `300s` instead of `7200s` in production config.
- **Status**: Verified

### BUG-005: Admin CSV Export Failure for >1000 Orders
- **Severity**: Medium | **Priority**: P2 | **Module**: Admin Panel
- **Environment**: Windows 11, Firefox 121
- **Reporter**: Talha Khan | **Date**: Jan 06, 2026
- **Steps to Reproduce**:
  1. Log in as Super Admin.
  2. Navigate to Orders Dashboard.
  3. Select a date range containing >1000 orders.
  4. Click 'Export to CSV'.
- **Expected Result**: A CSV file generates and downloads within 10 seconds.
- **Actual Result**: 500 Internal Server Error displayed in a modal popup.
- **Attachments**: `Admin_Export_500_Error.png`
- **Root Cause**: Node.js memory exhaustion; the stream buffer is not utilized for generating large CSV files.
- **Status**: Open

### BUG-006: Mobile Navigation Menu Fails to Close on Selection
- **Severity**: High | **Priority**: P2 | **Module**: Global UI / Mobile
- **Environment**: Android 13, Chrome Mobile
- **Reporter**: Talha Khan | **Date**: Jan 06, 2026
- **Steps to Reproduce**:
  1. Open the site on a mobile device.
  2. Tap the Hamburger icon to open the navigation drawer.
  3. Tap 'Electronics' category.
- **Expected Result**: The page routes to Electronics, and the drawer closes automatically.
- **Actual Result**: The background page routes, but the drawer remains permanently overlaid until manually closed.
- **Attachments**: `Mobile_Nav_Stuck.gif`
- **Root Cause**: Missing `onClick` trigger for internal navigation links to collapse the `Drawer` component.
- **Status**: In Progress

### BUG-007: Promo Code "SUMMER20" Applied Twice Consecutively
- **Severity**: High | **Priority**: P1 | **Module**: Checkout
- **Environment**: macOS 13, Safari 17
- **Reporter**: Talha Khan | **Date**: Jan 07, 2026
- **Steps to Reproduce**:
  1. Add an item ($100) to the cart and proceed to Checkout.
  2. Enter 'SUMMER20' into the promo box and click Apply (Total: $80).
  3. Enter 'SUMMER20' again and click Apply.
- **Expected Result**: Validation error: "Code already applied." Total remains $80.
- **Actual Result**: Code applies a second time, reducing the total to $64.
- **Attachments**: `Double_Promo_Exploit.png`
- **Root Cause**: The validation check only evaluates if the code is valid, not if it exists in the active cart discounts array.
- **Status**: Open

### BUG-008: Order Confirmation Email Not Sent (SendGrid Drop)
- **Severity**: Critical | **Priority**: P1 | **Module**: Notifications
- **Environment**: Backend Integration (All UIs)
- **Reporter**: Talha Khan | **Date**: Jan 07, 2026
- **Steps to Reproduce**:
  1. Complete a successful checkout with a valid test credit card.
  2. Arrive at the 'Thank You' redirect page.
  3. Check the provided inbox for the receipt.
- **Expected Result**: An HTML receipt email arrives within 2 minutes.
- **Actual Result**: No email is received (checked Spam folder). SendGrid dashboard shows event as 'Failed/Dropped'.
- **Attachments**: `SendGrid_Log.txt`
- **Root Cause**: The application is passing a reserved variable `{{order_id}}` as null in the email template JSON payload.
- **Status**: Fixed

### BUG-009: Filtering by "Under $25" Displays $50 Items
- **Severity**: High | **Priority**: P2 | **Module**: Search / Catalog
- **Environment**: Chrome 120
- **Reporter**: Talha Khan | **Date**: Jan 08, 2026
- **Steps to Reproduce**:
  1. Search for 'Headphones'.
  2. Click the 'Under $25' filter checklist box.
- **Expected Result**: Results update to only show items strictly < $25.00.
- **Actual Result**: Results show items ranging from $10 to $100.
- **Attachments**: `Filter_Bug_Screenshot.png`
- **Root Cause**: The Elasticsearch query parameter `lte: 25` is incorrectly mapped to the `gte` parameter in the backend resolver.
- **Status**: Verified

### BUG-010: "Add to Wishlist" Icon Disappears on Hover
- **Severity**: Low | **Priority**: P4 | **Module**: Product Cards
- **Environment**: Firefox, Desktop
- **Reporter**: Talha Khan | **Date**: Jan 08, 2026
- **Steps to Reproduce**:
  1. Hover over a product card on the Home page.
  2. Move the mouse cursor precisely over the 'Heart' (Wishlist) icon.
- **Expected Result**: Heart icon turns red or indicates hover state.
- **Actual Result**: The SVG completely disappears due to a CSS opacity bug (`opacity: 0` on hover instead of `1`).
- **Attachments**: `Hover_Glitch.gif`
- **Root Cause**: Typo in Tailwind class `hover:opacity-0`.
- **Status**: In Progress

### BUG-011: Review Form Accepts Empty Submissions
- **Severity**: Medium | **Priority**: P3 | **Module**: Product Reviews
- **Environment**: All Browsers
- **Reporter**: Talha Khan | **Date**: Jan 09, 2026
- **Steps to Reproduce**:
  1. Go to a product page and scroll to Reviews.
  2. Click the 'Write a Review' button.
  3. Leave the star rating empty and text area empty. Click 'Submit'.
- **Expected Result**: Validation prevents submission.
- **Actual Result**: A blank review with "0 stars" is published to the feed.
- **Attachments**: `Blank_Review_UI.png`
- **Root Cause**: Frontend JS validation is bypassed, and the DB schema lacks a `NOT NULL` constraint on the rating column.
- **Status**: Open

### BUG-012: Vendor Cannot Edit Existing Product Price
- **Severity**: High | **Priority**: P2 | **Module**: Vendor Admin
- **Environment**: Edge 119
- **Reporter**: Talha Khan | **Date**: Jan 09, 2026
- **Steps to Reproduce**:
  1. Log in as a Vendor.
  2. Navigate to 'My Products' and click 'Edit' on an existing active item.
  3. Change the price from 49.99 to 59.99 and hit 'Save'.
- **Expected Result**: "Product updated successfully" and price reflects 59.99.
- **Actual Result**: Error message: "Access Denied: You do not have permission to modify pricing."
- **Attachments**: `Vendor_Auth_Error.png`
- **Root Cause**: A recent RBAC (Role-Based Access Control) patch aggressively restricted price modifications to Super Admins only.
- **Status**: In Progress

### BUG-013: Searching "null" Crashes the Frontend React App
- **Severity**: Critical | **Priority**: P1 | **Module**: Search
- **Environment**: Chrome 120
- **Reporter**: Talha Khan | **Date**: Jan 10, 2026
- **Steps to Reproduce**:
  1. Click the main search bar.
  2. Type the strict string `null` and press enter.
- **Expected Result**: Returns "No results" or searches for the word "null".
- **Actual Result**: Entire page whitescreens. Console shows: `Uncaught TypeError: Cannot read properties of null (reading 'map')`.
- **Attachments**: `Console_Crash_Log.txt`
- **Root Cause**: The API returns an actual structural `null` instead of an empty array `[]` when the sanitized query matches the SQL keyword.
- **Status**: Open

### BUG-014: Password Reset Link is Invalid Immediately
- **Severity**: High | **Priority**: P1 | **Module**: Authentication
- **Environment**: All clients
- **Reporter**: Talha Khan | **Date**: Jan 10, 2026
- **Steps to Reproduce**:
  1. Click 'Forgot Password' and enter email.
  2. Open the reset email and click the generated link.
- **Expected Result**: Directed to 'Enter New Password' page.
- **Actual Result**: Displays error "This token has expired or is invalid."
- **Attachments**: None
- **Root Cause**: The Redis token generator uses a UTC timestamp, but the validation logic uses local server time, causing immediate expiry on cross-timezone deployments.
- **Status**: Fixed

### BUG-015: "Terms & Conditions" Link on Checkout Returns 404
- **Severity**: Medium | **Priority**: P3 | **Module**: Legal/Checkout
- **Environment**: Desktop Web
- **Reporter**: Talha Khan | **Date**: Jan 11, 2026
- **Steps to Reproduce**:
  1. Proceed to the final step of checkout.
  2. Click the 'Terms & Conditions' hyperlink next to the agreement checkbox.
- **Expected Result**: Legal page opens in a new tab.
- **Actual Result**: Navigates to a '404 Page Not Found' error.
- **Attachments**: `404_Legal.png`
- **Root Cause**: The markdown file for legal terms was renamed from `terms.md` to `terms-and-conditions.md` without updating the frontend router reference.
- **Status**: Open
