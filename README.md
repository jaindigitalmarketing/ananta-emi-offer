# Ananta — EMI offer landing page

A standalone offer page built on the exact layout, styling and content of
https://dreamananta.com/, reworked around the creative:
**3 BHK · ₹78 Lakhs · EMI from ₹8,499\* · Near Kolkata Airport**

## What's in the folder

```
index.html            the offer page
thank-you.html        post-submit page (copied from the live site)
site.webmanifest
assets/css/           the live site's stylesheets + offer.css (this page only)
assets/js/            the live site's scripts + offer.js (EMI calculator)
assets/images/        all photography, logos, floor-plan preview, location map
assets/brochures/     ananta-lifestyle.pdf (unlocked after an enquiry)
_reference-original-site.html   the live homepage as downloaded, for comparison
```

## How to publish

Upload the whole folder to a subfolder or subdomain, e.g.
`https://dreamananta.com/emi-offer/`. All paths are relative, so nothing
needs rewriting. If you publish at a different URL, update in `index.html`:
`<link rel="canonical">`, `og:url`, and the URLs in the JSON-LD block.

## What changed vs. the main site

| Section | Change |
|---|---|
| Title, description, OG/Twitter, JSON-LD | Rewritten around the offer; adds an `Offer` schema (₹78,00,000, limited availability) |
| Hero | "Your 3 BHK, from ₹8,499\* a month" + LIMITED PERIOD OFFER badge + 3 BHK · ₹78 Lakhs\* · 10 min from airport |
| Facts strip | EMI from ₹8,499\* and 3 BHK from ₹78 Lakhs\* replace "Starting from ₹62 Lakhs" and "Residences 2, 3 & 4 BHK" |
| New: The offer (`#emi`) | Offer panel, ledger (configuration / price / EMI / possession), three offer points, and an indicative home-loan EMI calculator |
| Nav | "The offer" and "EMI" added; CTA reads "Get the offer" |
| New: mid-page offer strip | Between the gallery and location |
| Enquiry form | "Get the EMI offer", submit "Get offer details", 3 BHK pre-selected |
| New: Offer terms | Full T&C block above the footer |
| Specs, plans, amenities, gallery, location, legacy, footer | Unchanged |

Highlights, specs, amenities, gallery, location, legacy and the RERA number
are byte-identical to the live site.

## Lead flow

Unchanged: `assets/js/lead-config.js` still posts to the RealtyBucket webhook
with `project: 'Ananta'`, so leads land in the same CRM bucket.

One line was added to `assets/js/leads.js` so this page's enquiries are
labelled distinctly in the CRM:

```js
{site_visit:'Site Visit Form', brochure:'Brochure Form',
 floor_plans:'Floor Plans Form', emi_offer:'EMI Offer Form'}
```

The main enquiry form uses `data-intent="emi_offer"` → CRM remarks read
**"EMI Offer Form | 3 BHK"**. The brochure and floor-plan forms are unchanged.

UTM parameters on the landing URL are captured and sent with the lead as
before, so tag your Meta/Google links as usual, e.g.
`?utm_source=facebook&utm_medium=paid&utm_campaign=ananta_emi_offer`.

## Things to confirm before going live

1. **The EMI scheme.** The page states ₹8,499\* exactly as the creative does
   and points visitors to the cost sheet for the plan. The "Offer terms"
   block is written generically — replace it with the actual scheme wording
   (subvention / pre-EMI / till-possession, lender name if applicable) that
   legal and the bank have approved.
2. **Price inclusions.** The terms say the price excludes GST, stamp duty and
   registration. Correct it if the ₹78 Lakhs is all-inclusive.
3. **Indexing.** The page is currently `index, follow` with its own canonical.
   If it is purely for paid traffic, switch the robots meta to
   `noindex, follow` to avoid competing with the main site.
4. **GTM.** The page carries the same container (GTM-5C8SVJ3Q) and pushes
   `generate_lead` with `form: 'emi_offer'` — add that to your conversion
   trigger if you want the offer page tracked separately.
