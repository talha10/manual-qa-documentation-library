# Test Cases — ShopEase v2.1

| TC_ID | Module | Test Case Title | Preconditions | Test Steps | Expected Result | Actual Result | Status | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC-001 | Registration | Register with valid details | User is on Registration page | 1. Enter valid First/Last name<br>2. Enter valid unique email<br>3. Enter valid password<br>4. Click 'Register' | Account is created, user redirected to Dashboard | Account created successfully | PASS | P1 |
| TC-002 | Registration | Register with existing email | User is on Registration page | 1. Enter details<br>2. Enter email of existing user<br>3. Click 'Register' | Validation error: "Email already exists" | Error message displayed | PASS | P2 |
| TC-003 | Registration | Password complexity rules | User is on Registration page | 1. Enter valid email<br>2. Enter password '123'<br>3. Click 'Register' | Error: "Password must be >= 8 chars, 1 uppercase, 1 symbol" | Error message displayed | PASS | P2 |
| TC-004 | Registration | Register with missing mandatory field | User is on Registration page | 1. Leave Email blank<br>2. Fill rest<br>3. Click 'Register' | Form cannot be submitted, inline "Required field" error | Validation prevents submission | PASS | P2 |
| TC-005 | Login | Login with valid credentials | User has existing account | 1. Enter correct email<br>2. Enter correct password<br>3. Click 'Login' | User authenticated, redirected to Home Page | Logged in successfully | PASS | P1 |
| TC-006 | Login | Login with wrong password | User has existing account | 1. Enter correct email<br>2. Enter incorrect password<br>3. Click 'Login' | Error: "Invalid credentials." | Error displayed | PASS | P1 |
| TC-007 | Login | Account lockout after 5 attempts | User has existing account | 1. Attempt login with wrong password 5 consecutive times | Error: "Account locked for 15 minutes." | Account gets locked | PASS | P2 |
| TC-008 | Login | Verify 'Remember Me' | User on Login page | 1. Check 'Remember Me'<br>2. Login<br>3. Close browser & reopen<br>4. Revisit site | User should remain logged in | User session persists | PASS | P3 |
| TC-009 | Login | Logout functionality | User is logged in | 1. Click Profile icon<br>2. Click 'Logout' | Session destroyed, redirected to Login page | Logged out successfully | PASS | P1 |
| TC-010 | Search | Search by exact keyword | Home page loaded | 1. Enter "Mechanical Keyboard" in search<br>2. Press Enter | Results match keyword exactly | Results displayed | PASS | P1 |
| TC-011 | Search | Search with no results | Home page loaded | 1. Enter "xyz123abc" in search<br>2. Press Enter | "No products found" message | Message displayed | PASS | P3 |
| TC-012 | Search | Search filter by category | Search results displayed | 1. Select 'Electronics' from category filter dropdown | Only electronics items are displayed | Filter functions correctly | PASS | P2 |
| TC-013 | Search | Search filter by price range | Search results displayed | 1. Set price $50 - $100<br>2. Apply filter | All displayed products cost between $50 and $100 | Results reflect price bracket | PASS | P2 |
| TC-014 | Search | Sort by Price: Low to High | Search results displayed | 1. Click 'Sort by'<br>2. Select 'Price: Low to High' | Products ascend in price | Sorted correctly | PASS | P2 |
| TC-015 | Cart | Add item to cart | Viewing product page | 1. Click 'Add to Cart'<br>2. Check Cart counter | Item added, counter increments by 1 | Added successfully | PASS | P1 |
| TC-016 | Cart | Add multiple distinct items | Product catalog | 1. Add Item A<br>2. Add Item B<br>3. Open Cart | Cart shows 2 distinct rows | Both items present | PASS | P1 |
| TC-017 | Cart | Update item quantity in cart | Cart page | 1. Change qty from 1 to 3<br>2. Click Update | Subtotal reflects new qty (Item Price * 3) | Subtotal updated | PASS | P1 |
| TC-018 | Cart | Max quantity limit enforcement | Cart page | 1. Set qty to 100 for an item with 10 stock | Error: "Requested quantity exceeds available stock" | Validation prevents update | PASS | P2 |
| TC-019 | Cart | Remove item from cart | Cart has items | 1. Click 'Remove' icon next to item | Item disappears, total updates | Item removed | PASS | P1 |
| TC-020 | Cart | Empty entire cart | Cart has items | 1. Click 'Empty Cart' | Cart is cleared, "Cart is empty" message | Cart emptied | PASS | P3 |
| TC-021 | Checkout | Verify guest checkout | Unauthenticated, Cart has item | 1. Proceed to Checkout<br>2. Select 'Continue as Guest'<br>3. Fill details | Checkout proceeds without forcing registration | Guest flow works | PASS | P1 |
| TC-022 | Checkout | Verify shipping calculations | Checkout page | 1. Enter Zip 90210<br>2. Change method to 'Express' | Shipping fee updates accordingly | Rates update dynamically | PASS | P2 |
| TC-023 | Payment | Successful Credit Card Payment | Checkout Payment Step | 1. Enter Test Visa card<br>2. Click 'Pay Now' | Payment succeeds, order confirmation screen | Order created successfully | PASS | P1 |
| TC-024 | Payment | Declined Credit Card Handling | Checkout Payment Step | 1. Enter Test Card (Decline mode)<br>2. Click 'Pay Now' | Error: "Payment declined by bank." | Handled gracefully | PASS | P1 |
| TC-025 | Payment | Valid Promo Code application | Checkout Summary Phase | 1. Enter 'SUMMER20'<br>2. Click 'Apply' | Total discounted by 20% | Discount applied | PASS | P2 |
| TC-026 | Payment | Invalid/Expired Promo Code | Checkout Summary Phase | 1. Enter 'INVALID'<br>2. Click 'Apply' | Error: "Promo code invalid or expired" | Error displayed | PASS | P3 |
| TC-027 | Payment | Promo code applied twice | Checkout Summary Phase | 1. Enter valid code<br>2. Enter same code again | Error: "Limit reached" or "Already applied" | Second application blocked | PASS | P2 |
| TC-028 | Tracking | View Order History | Authenticated user | 1. Navigate to Profile > Orders | Complete list of past orders is visible | Orders list loads | PASS | P2 |
| TC-029 | Tracking | Status transitions visibility | Viewing specific Order | 1. View order status (e.g., 'Shipped') | Correct status timeline is shown | Correct state displayed | PASS | P2 |
| TC-030 | Admin | Add new product listing | Admin is logged in | 1. Navigate to Catalog > Add Product<br>2. Enter details/images<br>3. Save | Product created and visible on front-end | Product published successfully | PASS | P1 |
| TC-031 | Admin | Deactivate customer account | Admin is logged in | 1. Go to Users list<br>2. Click deactivate on a user | User receives email, cannot login anymore | Deactivated properly | PASS | P2 |
| TC-032 | Admin | Export order list to CSV | Admin is logged in | 1. Navigate to Orders<br>2. Click 'Export CSV' | File downloads locally with order data | Exports successfully | PASS | P3 |
