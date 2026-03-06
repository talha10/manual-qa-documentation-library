# Test Data Guide — ShopEase v2.1

## Overview
This guide provides the necessary data required to execute the test cases for the ShopEase platform.

### 1. Email Format Boundaries
| Description | Data | Expected Result |
| :--- | :--- | :--- |
| Valid standard email | `test.user+1@shopease.io` | ACCEPTED |
| Valid long email | `very.long.email.address.name@domain.co.uk` | ACCEPTED |
| Invalid - missing @ | `testuser2shopease.io` | REJECTED |
| Invalid - missing domain | `testuser3@.com` | REJECTED |
| Invalid - spaces | `test user@shopease.io` | REJECTED |

### 2. Password Boundary Value Analysis
- **Valid (Exact Lower Bound)**: `A1!bcdef` (8 chars, 1 upper, 1 num, 1 spec)
- **Invalid (Under Lower Bound)**: `A1!bcde` (7 chars)
- **Valid (Long Bound)**: 128-character alphanumeric string featuring upper, lower, symbols.
- **Invalid (Missing Complexity)**: `abcdefghij` (10 chars, missing upper/num/spec)

### 3. Product Price Boundary Testing
- **Valid (Standard)**: `49.99`
- **Valid (Max)**: `99999.99`
- **Valid (Edge)**: `0.01`
- **Invalid (Zero)**: `0.00`
- **Invalid (Negative)**: `-10.00`
- **Invalid (Too many decimals)**: `15.999`

### 4. Credit Card Test Numbers (Stripe Test Environment)
| Brand | Card Number | CVC | Date | Behavior Expected |
| :--- | :--- | :--- | :--- | :--- |
| Visa | `4242 4242 4242 4242` | Any | Any Future | Successful Charge |
| Mastercard | `5555 5555 5555 4444` | Any | Any Future | Successful Charge |
| Visa (Decline) | `4000 0000 0000 0002` | Any | Any Future | Card Declined |
| Visa (NSF) | `4000 0000 0000 0010` | Any | Any Future | Insufficient Funds |
| Invalid Num | `4111 1111 1111 1111` | Any | Any Future | Invalid Card Number |

### 5. Promo Code Test Data
- `SUMMER20` (Valid, 20% discount, unlimited uses)
- `WELCOME10` (Valid, 10% discount, single-use per customer)
- `EXPIRED50` (Invalid, expired condition triggered)
- `MAXREACHED` (Invalid, global usage limit exceeded)

### 6. Equivalence Partitioning for Search Filters (Price)
| Partition | Input Value | Expected Catalog Response |
| :--- | :--- | :--- |
| Valid Class 1 ($0 - $50) | `25.00` | Display items <= 50.00 |
| Valid Class 2 ($50 - $200) | `100.00` | Display items 50.01 to 200.00 |
| Valid Class 3 (Over $200) | `500.00` | Display items > 200.00 |

### 7. SQL Queries to Seed Test Database
To rapidly set up environments, run the following via `psql`:

```sql
-- Seed 5 Test Users
INSERT INTO users (id, email, password_hash, role) VALUES 
('u1', 'test1@admin.com', '$2b$10$hash', 'admin'),
('u2', 'vendorA@shop.com', '$2b$10$hash', 'vendor');

-- Seed 3 Test Products
INSERT INTO products (id, title, price, stock, vendor_id) VALUES
('p1', 'Mechanical Keyboard', 129.99, 50, 'u2'),
('p2', 'Wireless Mouse', 49.99, 10, 'u2');
```
