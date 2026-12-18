# Shanqun Builds — Validation Experiments

A two-week, build-in-public validation experiment by Shanqun (Jie Chen), an indie builder in
Shenzhen. Two small tools are being tested for real demand before either is built properly.

**Nothing here is for sale. No payment is taken, no pre-orders, no checkout.**
Pages collect waitlist emails and pay-intent signals only. Planned prices are shown so that
"I'd pay for this" answers mean something.

## The two experiments

| Page | What it tests | Planned pricing |
|---|---|---|
| [`/sku/`](sku/) | Bulk-rename Shopify / Etsy / eBay product images to a `SKU_1.jpg` convention, matched in the browser — files never leave the seller's computer | Free up to 20 files, then $9/month or $29 lifetime |
| [`/subtitles/`](subtitles/) | A local, offline Chinese–English bilingual subtitle workflow pack for creators posting to TikTok / Shorts / Reels | $29 one-time |

Also included: a free guide, [product image naming convention](guide/product-image-naming/),
and a root index linking everything together.

## How the experiment runs

- **Window:** 2026-12-18 → decision on the evening of **2027-01-01**.
- **Continue bar (per direction):** ≥300 qualified visitors, ≥5% waitlist-email conversion,
  ≥10 people with explicit pay intent at the planned price, ≥3 target users willing to send a sample.
- **Stop rule:** a direction that misses the bar is stopped, not built. If both pass, only one
  gets built first.
- Traffic comes from build-in-public posts and community write-ups. No ads, no bought followers,
  no fake scarcity, no fake original prices.

## Wiring

- **Email collection:** both landing pages post waitlist sign-ups to a Formspree form.
- **Visitor counting:** every page loads the Cloudflare Web Analytics beacon (privacy-friendly,
  no cookies) so the ≥300-visitor bar can be measured honestly.

## Notes

- Static HTML only, no build step. Hosted on GitHub Pages.
- The SKU page demo runs entirely in the visitor's browser; no files are uploaded.
- Also free: [AI Subscription True-Cost Calculator](https://jiechen435-chenjie.github.io/ai-subscription-true-cost/).
