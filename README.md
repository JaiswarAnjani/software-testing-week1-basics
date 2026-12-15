# Week 1: Testing Basics — SauceDemo

**Software Testing Internship — Week 1**

By Anjani Jaiswar

## What This Project Covers

This Week 1 task was to understand why and how software is tested:

1. **Two articles read** on software testing, with links:
   - Software Testing Types: Why They Matter — Original Software: https://originalsoftware.com/introduction-why-understanding-software-testing-types-matters/
   - 20+ Types of Software Testing Every QA Must Know — HeadSpin: https://www.headspin.io/blog/types-of-software-tests-and-what-you-need-to-know-about-them
2. **Manual vs automation testing** and **functional vs non-functional testing**, explained in about 150 words with examples.
3. **Six testing types** explained in 1–2 lines each with an example: unit, integration, system, acceptance, smoke and regression testing.
4. **Website selected for testing:** SauceDemo (Swag Labs) — https://www.saucedemo.com/

## SauceDemo: 8 Features Verified Live

1. Login with demo users (valid, wrong password, locked_out_user)
2. Product listing — 6 products, $7.99 to $49.99
3. Product sorting — Name (A to Z), Name (Z to A), Price (low to high), Price (high to low)
4. Product detail page
5. Add to cart / remove with cart badge count
6. Shopping cart page
7. Checkout information form with validation
8. Checkout overview (item total, tax, final total) and side menu (All Items, About, Logout, Reset App State)

## Worked Example

- Sort by Price (low to high): first Sauce Labs Onesie ($7.99), last Sauce Labs Fleece Jacket ($49.99)
- Cart: Sauce Labs Backpack ($29.99) + Sauce Labs Bike Light ($9.99), badge = 2
- Checkout Overview: Item total $39.98 + Tax $3.20 = **Total $43.18** (verified: 29.99 + 9.99 = 39.98)

## Files in This Repository

- `Week1_Testing_Basics_Report.docx` — 3-page report (Word)
- `Week1_Testing_Basics_Report.pdf` — same report (PDF)
- `saucedemo-flow.png` — main user flow diagram used in the report
