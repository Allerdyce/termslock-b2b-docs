# Shopify App Store Listing Copy — TermsLock: B2B PO, Tax & Net-30 Checkout Rules

**App Name:** TermsLock: B2B PO, Tax & Net-30 Checkout Rules
**App Handle:** `termslock-b2b-checkout-rules`
**App Package ID:** `com.evidencepair.shopify.termslock`
**API Version:** `2026-10`
**Category:** Checkout > Checkout validation & Payment customization

---

## 1. Tagline (100 Characters Max)
Enforce B2B PO numbers, block freight PO Boxes, validate MOQs & lock Net-30 invoice payment terms.

---

## 2. Short Description (Introduction)
Stop chasing missing Purchase Order numbers, eating 2.9% credit card fees on $5,000+ wire orders, or dealing with carrier returns from PO Box addresses on LTL pallet shipments. **TermsLock** uses native Shopify Functions (`2026-10`) to validate `cart.poNumber` and `cart.billingAddress` inline at checkout and dynamically lock `Net-30 / Invoice` gateways to verified wholesale buyers—all in `<1ms` with zero external servers.

---

## 3. Key Feature Highlights

1. **Native `$.cart.poNumber` Format & Threshold Gate:**
   - Require valid Purchase Order numbers matching your corporate regex (e.g., `^PO-[0-9]{5,10}$`) on B2B checkouts at or above your PO amount (default `$1,000.00`; `$0` means every B2B order), and on every order from buyers tagged `Net-30` or `Approved-Wholesale`. Any PO a buyer enters is checked against your format.
   - Displays clear inline errors directly under the native Shopify Checkout PO Number field (`$.cart.poNumber`) when the buyer completes the order.

2. **Freight PO Box Blocker & Corporate Billing Gate (`$.cart.billingAddress.*`):**
   - Automatically block PO Box addresses (`$.cart.billingAddress.address1`) when the cart contains `Freight` or `Pallet` SKUs.
   - Require a registered legal company name (`$.cart.billingAddress.company`) and optional VAT/EIN tax identifier prefix on wholesale orders.

3. **Net-30 & High-Value Payment Method Gate (`purchase.payment-customization.run`):**
   - Hide `Net-30`, `Invoice`, and `Manual Payment` options unless the buyer has the `Net-30` / `Approved-Wholesale` tag **AND** a valid `cart.poNumber`.
   - Hide Cash on Delivery (`COD`) on B2B orders and hide high-fee credit card gateways when cart total reaches `$5,000.00+`.

4. **Wholesale MOQ, Case-Pack Multipliers & Live Dry-Run Simulator:**
   - Enforce minimum wholesale order subtotals (`$500.00` MOQ), `6x`/`12x` case-pack quantity multiples, and Hazmat SKU compatibility rules.
   - Preview exact validation errors and hidden payment methods in real time with the built-in **Dry-Run Checkout Simulator**.

---

## 4. Pricing Tiers (`appSubscriptionCreate`)

- **B2B Standard — `$39.00 / month` (14-Day Free Trial):**
  - Native `$.cart.poNumber` Regex & Threshold Validation
  - Freight & Pallet PO Box Blocker (`$.cart.billingAddress.address1`)
  - Corporate Billing Company Requirement (`$.cart.billingAddress.company`)
  - Wholesale MOQ Subtotal & `6x`/`12x` Case-Pack Multipliers
  - Live Dry-Run Checkout Simulator

- **Plus & Enterprise — `$99.00 / month` (14-Day Free Trial):**
  - Everything in B2B Standard
  - Net-30 & Manual Invoice Payment Method Gate (Lock by Tag + Valid PO)
  - High-Value `$5,000+` Credit Card & COD Gateway Shield
  - Hazmat Incompatible SKU Matrix
  - Unlimited Rule Profiles & Priority Engineering Support

---

## 5. App Store Assets Checklist (Flattened 24-Bit RGB PNG, No Alpha)

- `docs/shopify-store/screenshots/app-icon-1200x1200.png` (`1200×1200px`, 24-bit RGB)
- `docs/shopify-store/screenshots/01-b2b-po-number-checkout-validation.png` (`1600×900px`, 24-bit RGB)
- `docs/shopify-store/screenshots/02-net30-payment-method-customization.png` (`1600×900px`, 24-bit RGB)
- `docs/shopify-store/screenshots/03-wholesale-moq-dryrun-simulator.png` (`1600×900px`, 24-bit RGB)
