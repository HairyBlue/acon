# Amazon FBA & Seller Central Operations Playbook

## Use this when
Evaluating product/ASIN opportunities, optimizing Amazon titles/bullets/A+/backend search terms, auditing Sponsored Ads reports, or managing FBA restock and customer review root causes.

## Process
1. **ASIN, Competitor & Net FBA Unit Economics:**
   - Mine competitor `1-to-3-star` reviews and Q&A for recurring physical/packaging/expectation failures to pinpoint differentiation.
   - Compute real net margin: `Sale Price - Referral Fee - FBA Fulfillment Fee - Landed COGS - Monthly Storage - Returns/Promo Allowance - Target TACOS Buffer`. Flag thin margins (`<20%` pre-ad or negative post-TACOS).
2. **TOS-Safe Listing SEO & Backend Keywords:**
   - Map high-intent keywords across Title, 5 benefit-led Bullet Points, A+ Content modules, and deduplicated Backend Search Terms (`<=250 bytes` UTF-8, no punctuation, no competitor brands, no plural/singular spam).
   - Enforce Amazon TOS: zero unverified medical/pesticide/guarantee claims, zero promo pricing text, zero external links.
3. **PPC Wasted-Spend & Bid Audit:**
   - From Search Term Reports, flag zero-order high-spend bleeders for **Negative Exact / Negative Phrase**, harvest profitable converting customer terms into Exact/Product campaigns, and align bids against break-even ACOS (`pre-ad margin %`) and target TACOS.
4. **FBA Inventory, Stranded SKUs & Return Triage:**
   - Calculate `Days of Cover` vs. supplier + freight + FBA check-in lead time to set reorder dates; flag stranded/suppressed/excess-fee SKUs and map return reasons to product or listing-clarity fixes.

## Guardrails
- Never change live Seller Central prices, listings, ad budgets, bids, or inventory orders without explicit user approval.
