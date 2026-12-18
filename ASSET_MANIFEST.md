# White Bridge Funding — Email Asset Manifest

This repository holds White Bridge Funding marketing image assets and email HTML sources.

## V6.3 campaign

- Original portrait: https://raw.githubusercontent.com/WHITE-BRIDGE-FUNDING-GROUP-LLC/email-assets/main/images/white-bridge/v6.3/hero-portrait.jpg
- Editable email HTML source: [templates/whitebridge-v6.3-email.html](templates/whitebridge-v6.3-email.html)

## Shared image assets

- WhatsApp: https://raw.githubusercontent.com/WHITE-BRIDGE-FUNDING-GROUP-LLC/email-assets/main/images/white-bridge/shared/whatsapp-icon.png
- Calendar: https://raw.githubusercontent.com/WHITE-BRIDGE-FUNDING-GROUP-LLC/email-assets/main/images/white-bridge/shared/calendar-icon.png
- Website: https://raw.githubusercontent.com/WHITE-BRIDGE-FUNDING-GROUP-LLC/email-assets/main/images/white-bridge/shared/website-icon.png
- Instagram: https://raw.githubusercontent.com/WHITE-BRIDGE-FUNDING-GROUP-LLC/email-assets/main/images/white-bridge/shared/instagram-icon.png
- LinkedIn: https://raw.githubusercontent.com/WHITE-BRIDGE-FUNDING-GROUP-LLC/email-assets/main/images/white-bridge/shared/linkedin-icon.png
- Brand logo: https://raw.githubusercontent.com/WHITE-BRIDGE-FUNDING-GROUP-LLC/email-assets/main/images/white-bridge/shared/logo-original.png

## Historical V6.2 sources

- Desktop: https://raw.githubusercontent.com/WHITE-BRIDGE-FUNDING-GROUP-LLC/email-assets/main/images/white-bridge/v6.2/hero-desktop.jpg
- Mobile: https://raw.githubusercontent.com/WHITE-BRIDGE-FUNDING-GROUP-LLC/email-assets/main/images/white-bridge/v6.2/hero-mobile.jpg

## Usage notes

- All email image references should be public HTTPS `<img src="...">` URLs. Never embed images as `data:image` or depend solely on CSS background images.
- Do not use private GitHub repositories for publicly visible email assets.
- Version assets under their own folders to avoid old email designs unexpectedly changing.
- Public GitHub raw-file links are suitable for internal testing; for high-volume production campaigns, move hosted assets to a proper CDN, branded static-asset domain, or Brevo media library and update the email HTML.
- Public repository: do not commit recipient/customer data, API keys, or other secrets.

## December 15, 2026 — January Cash Flow Readiness (v01)

- Brevo draft ID: 164 (not scheduled; recipients unassigned).
- [Original HTML](templates/campaigns/2026-12-15-january-cash-flow-readiness/v01/email.html)
- [Actual saved Brevo HTML](templates/campaigns/2026-12-15-january-cash-flow-readiness/v01/email-brevo-saved.html)
- [Asset map and QA limitations](templates/campaigns/2026-12-15-january-cash-flow-readiness/v01/asset-map.json)
- Three existing approved-layout-v1 icons are reused for internal testing; production hosting and unauthenticated URL checks remain unresolved. Exact original of the website-hosted logo is not established. Didi approval and inbox QA are pending. Old Brevo draft 163 remains pending manual deletion.

## December 15, 2026 — January Cash Flow Readiness (v02, internal review)

- Brevo draft 164 updated; no recipients or schedule.
- [Original uploaded hero](images/white-bridge/campaigns/2026-12-15-january-cash-flow-readiness/v02/hero-original.webp) and [email JPEG](images/white-bridge/campaigns/2026-12-15-january-cash-flow-readiness/v02/hero-desktop.jpg).
- [Intended HTML](templates/campaigns/2026-12-15-january-cash-flow-readiness/v02/email.html), [saved Brevo HTML](templates/campaigns/2026-12-15-january-cash-flow-readiness/v02/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-15-january-cash-flow-readiness/v02/asset-map.json).
- Hero uses a commit-pinned GitHub raw URL for internal review only. Public URL request failed DNS resolution; Brevo production hosting, inbox QA and Didi approval pending. v01 retained.

## December 15, 2026 — January Cash Flow Readiness (v03, poster template)

- Brevo draft 164 updated with user-supplied poster layout; no recipients or schedule.
- [Intended HTML](templates/campaigns/2026-12-15-january-cash-flow-readiness/v03/email.html), [saved Brevo HTML](templates/campaigns/2026-12-15-january-cash-flow-readiness/v03/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-15-january-cash-flow-readiness/v03/asset-map.json).
- Reuses v02 hero JPEG at the verified repository commit and existing approved-layout-v1 icons. Relative poster path replaced with pinned GitHub raw URL for internal review only.
- Saved draft matches intended HTML after normalizing ampersands and surrounding whitespace; all image and CTA URLs match. Unauthenticated URL validation failed at DNS; production Brevo hosting, inbox QA and Didi approval pending. v01 and v02 retained.

## December 17, 2026 — Look Beyond the Payment (v01, internal review)

- [Email HTML](templates/campaigns/2026-12-17-look-beyond-payment/v01/email.html), [asset map](templates/campaigns/2026-12-17-look-beyond-payment/v01/asset-map.json), [campaign notes](templates/campaigns/2026-12-17-look-beyond-payment/v01/campaign-notes.md).
- Reuses the original shared logo and V8 financial desk photo, pinned to their verified repository commit. Public image validation, production Brevo hosting, inbox tests and Didi approval pending.
- No Brevo campaign created or scheduled.

## December 17, 2026 — Look Beyond the Payment (v01, Brevo draft)

- Brevo campaign 165; draft, not scheduled or sent. Verified sender Boris Kataev (ID 3) and recipient lists 18 and 19.
- [Source HTML](templates/campaigns/2026-12-17-look-beyond-payment/v01/email.html), [saved Brevo HTML](templates/campaigns/2026-12-17-look-beyond-payment/v01/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-17-look-beyond-payment/v01/asset-map.json).
- Saved HTML matches source after normalizing ampersands and surrounding whitespace. Image and CTA URLs match; public URL validation, production image hosting, suppression and overlap checks, inbox QA and Didi approval remain pending.

## December 17, 2026 — The True Cost of Business Financing (v02, reference theme)

- Brevo campaign 165 updated in place; draft, not scheduled or sent. Sender Boris Kataev (ID 3), recipient lists 18 and 19 retained.
- [Original reference HTML](templates/campaigns/2026-12-17-look-beyond-payment/v02/reference-original.html), [Brevo-ready source](templates/campaigns/2026-12-17-look-beyond-payment/v02/email.html), [saved Brevo HTML](templates/campaigns/2026-12-17-look-beyond-payment/v02/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-17-look-beyond-payment/v02/asset-map.json).
- [Exact supplied hero JPEG](images/white-bridge/campaigns/2026-12-17-look-beyond-payment/v02/hero-desktop.jpg), archived and byte-verified. Local image path replaced with commit-pinned GitHub raw URL for internal review. Existing reference logo and three icons retained.
- Saved draft matches intended HTML after normalization of ampersands and surrounding whitespace; image and CTA URLs match. Public image availability, production Brevo hosting, inbox rendering, audience suppression/overlap checks and Didi approval remain pending. v01 retained.

## December 17, 2026 — The True Cost of Business Financing (v03, WhatsApp CTA)

- Brevo draft 165 updated in place; verified draft, no schedule, zero sent. Sender Boris Kataev and lists 18/19 unchanged.
- [Updated HTML](templates/campaigns/2026-12-17-look-beyond-payment/v03/email.html), [saved Brevo HTML](templates/campaigns/2026-12-17-look-beyond-payment/v03/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-17-look-beyond-payment/v03/asset-map.json).
- Reused [original WhatsApp PNG](images/white-bridge/shared/whatsapp-icon.png) from campaign 111 and V6.3; pinned image URL, green #137A32 background, white text, unchanged shared WhatsApp link. Only WhatsApp button modified; v02 retained.
- Saved HTML matches source after normalizing ampersands and surrounding whitespace. Public image loading, production hosting, inbox QA, audience suppression/overlap checks and Didi approval remain pending.

## December 17, 2026 — The True Cost of Business Financing (v04, matching WhatsApp icon)

- Brevo draft 165 updated and verified unscheduled; recipient lists and sender unchanged.
- [Green-background WhatsApp PNG](images/white-bridge/campaigns/2026-12-17-look-beyond-payment/v04/whatsapp-icon-green.png) derived from original shared icon; exact background #137A32, white symbol. Prior assets unchanged.
- [Source HTML](templates/campaigns/2026-12-17-look-beyond-payment/v04/email.html), [saved Brevo HTML](templates/campaigns/2026-12-17-look-beyond-payment/v04/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-17-look-beyond-payment/v04/asset-map.json). Saved content matches after normalization; public image and inbox tests, production hosting, audience QA and Didi approval remain pending.

## December 24, 2026 — Christmas Greetings (v01, Brevo draft)

- Brevo campaign 166 created and verified draft, no schedule, zero sent; Boris Kataev sender ID 3, lists 18 and 19.
- [Source HTML](templates/campaigns/2026-12-24-christmas-greetings/v01/email.html), [saved Brevo HTML](templates/campaigns/2026-12-24-christmas-greetings/v01/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-24-christmas-greetings/v01/asset-map.json).
- Relationship-focused holiday greeting with original shared logo, live navy/cream/gold greeting and gold stars; no promotional funding CTA. Saved HTML matches source after normalizing ampersands and whitespace.
- Production logo hosting and public URL verification, inbox tests, audience overlap and suppression review, and Didi approval pending.

## December 24, 2026 — Christmas Greetings (v02, image header)

- Brevo campaign 166 updated in place; verified draft, not scheduled, zero sent. Boris sender ID 3 and recipient lists 18 and 19 retained.
- [Header JPEG](images/white-bridge/campaigns/2026-12-24-christmas-greetings/v02/hero-desktop.jpg) exact uploaded bytes verified; 1200 x 675, 296363 bytes, commit-pinned for internal review.
- [Source HTML](templates/campaigns/2026-12-24-christmas-greetings/v02/email.html), [saved Brevo HTML](templates/campaigns/2026-12-24-christmas-greetings/v02/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-24-christmas-greetings/v02/asset-map.json). Saved HTML matches source after normalization. v01 retained.
- Public image loading, Brevo production image hosting, received-email tests, audience suppression/overlap review and Didi approval pending.

## December 24, 2026 — Refined Christmas Appreciation (v02, artwork)

- Brevo campaign 169 updated in place: verified draft, no recipients, no schedule, zero sent. Campaign 167 was not changed. White Bridge Funding sender ID 2 retained.
- [Approved refined artwork JPEG](images/white-bridge/campaigns/2026-12-24-christmas-appreciation/v02/refined-artwork.jpg) (1122 x 1402), commit-pinned and verified via public HTTPS download against local JPEG bytes: SHA-256 4edce297abd2b2b6ff60b5f402a5a30daa7dafa15a11d850fc07c33c8c64cff1. The approved PNG remains in the user's saved files; JPEG is the optimized email copy.
- [Source HTML](templates/campaigns/2026-12-24-christmas-appreciation/v02/email.html), [saved Brevo HTML](templates/campaigns/2026-12-24-christmas-appreciation/v02/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-24-christmas-appreciation/v02/asset-map.json). Source and saved HTML match; no promotional CTA. Internal review only; production Brevo media hosting, inbox tests and Didi's send approval remain pending.

## December 24, 2026 — Refined Christmas Appreciation (v03, lighter ivory)

- Brevo draft 169 updated with approved lighter-background artwork only. Version v02 and campaign 167 unchanged. Verified unscheduled, no recipients, zero sent; sender ID 2 retained.
- [Lighter artwork JPEG](images/white-bridge/campaigns/2026-12-24-christmas-appreciation/v03/lighter-artwork.jpg), 1122 x 1402, commit-pinned and downloaded via public HTTPS; verified identical to local optimized JPEG (SHA-256 bc2153d761ad0237bdac55c74a08e454ce2ad71f86dd88e910f9a497c2251217).
- [Source HTML](templates/campaigns/2026-12-24-christmas-appreciation/v03/email.html), [saved Brevo HTML](templates/campaigns/2026-12-24-christmas-appreciation/v03/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-24-christmas-appreciation/v03/asset-map.json). Saved HTML matches source; only image URL changed. Internal review; production Brevo media hosting and inbox testing remain pending, as does Didi's send approval.

## December 24, 2026 — Refined Christmas Appreciation (v04, blended email background)

- Brevo draft 169 updated only to blend the surrounding email and footer background with the lighter artwork: sampled warm ivory #FAF0E7. v03 artwork retained unchanged. Campaign 167 untouched.
- [Source HTML](templates/campaigns/2026-12-24-christmas-appreciation/v04/email.html), [saved Brevo HTML](templates/campaigns/2026-12-24-christmas-appreciation/v04/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-24-christmas-appreciation/v04/asset-map.json). Readback matches source; verified draft, no schedule, no recipients, zero sent. Production media hosting, a fresh inbox test and Didi's send approval remain pending.

## December 24, 2026 — Refined Christmas Appreciation (v05, linked logo)

- Brevo draft 169 updated to link only the top logo-header area to https://whitebridgefunding.com/. The approved v03 artwork was sliced at its existing header boundary without redesign; the remaining greeting is not linked. Blended ivory #FAF0E7 preserved.
- [Logo header](images/white-bridge/campaigns/2026-12-24-christmas-appreciation/v05/logo-header.jpg) and [greeting body](images/white-bridge/campaigns/2026-12-24-christmas-appreciation/v05/greeting-body.jpg), verified public HTTPS URLs and locally matching bytes. Both versions remain archived.
- [Source HTML](templates/campaigns/2026-12-24-christmas-appreciation/v05/email.html), [saved Brevo HTML](templates/campaigns/2026-12-24-christmas-appreciation/v05/email-brevo-saved.html), [asset map](templates/campaigns/2026-12-24-christmas-appreciation/v05/asset-map.json). Saved HTML matches source. Draft, no schedule, zero sent; sender ID 2 and existing recipient lists 18 and 19 unchanged; campaign 167 untouched. Production media hosting and fresh inbox click/render testing remain pending.
