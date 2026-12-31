# Test Execution Log – SauceDemo

## Environment

- **Application:** https://www.saucedemo.com/
- **Operating System:** Windows 11 (64-bit)
- **Browser:** Opera GX
- **Browser Version:** Not recorded
- **Account:** `standard_user`
- **Execution Date:** 2026-12-29

## Execution Summary

| Status | Count |
|---|---:|
| PASS | 13 |
| FAIL | 2 |
| NOT RUN | 1 |
| **Total** | **16** |

## Executed Test Cases

| Test Case ID | Test | Status | Execution Notes |
|---|---|---|---|
| SD-001 | Login with valid credentials | PASS | Login succeeded and the Products page loaded. |
| SD-002 | Login with an incorrect password | FAIL | Authentication error appeared, but its text overflowed the red border of the error container. See BUG-001. |
| SD-003 | Login with an incorrect username | FAIL | Authentication error appeared, but its text overflowed the red border of the error container. See BUG-001. |
| SD-004 | Login with empty fields | PASS | The username-required validation message appeared. |
| SD-005 | Sort products by name A to Z | PASS | Product names appeared in ascending order when read row by row. |
| SD-006 | Sort products by name Z to A | PASS | Product names appeared in descending order when read row by row. |
| SD-007 | Sort products by price low to high | PASS | Product prices appeared in ascending order. |
| SD-008 | Sort products by price high to low | PASS | Product prices appeared in descending order. |
| SD-009 | Add products to the cart | PASS | Backpack and Fleece Jacket were added successfully. |
| SD-010 | Verify cart contents | PASS | Both products and their matching names and prices were displayed. Product images were not visible; this was recorded as an observation only. |
| SD-011 | Remove a product from the cart | PASS | The selected product was removed successfully. |
| SD-012 | Continue checkout with customer information | PASS | The Checkout: Overview page loaded successfully. No error messages were displayed, and the order information was clearly visible. |
| SD-013 | Verify checkout order summary | PASS | The product, price, payment and shipping information were displayed correctly. The item total was $29.99, tax was $2.40, and the final total was $32.39. |
| SD-014 | Complete checkout | PASS | The Checkout: Complete! page displayed the order confirmation message. No errors were shown, and the Back Home button was visible. |
| SD-015 | Return to the home page after checkout | PASS | The Products page loaded successfully. The Sauce Labs Backpack was available for purchase, the cart count was reset to 0, and no errors were displayed. |

## Not Run

| Test Case ID | Test | Status | Notes |
|---|---|---|---|
| SD-016 | Logout from the application | NOT RUN | Not executed yet. |

## Notes

- Test results are based on manual execution in the browser.
- The two login UI failures are linked to the same issue documented in `bug-reports/BUG-001-login-error-layout.md`.
- The missing product images in the cart have not been classified as a defect because this observation alone does not establish that the behavior is incorrect.
- SD-016 is documented but has not yet been executed.
