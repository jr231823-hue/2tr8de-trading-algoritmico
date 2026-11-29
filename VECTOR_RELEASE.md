# Framework Vector release — 2026-11-29

Adds Vector ($297, 4 group sessions), recommended Vector + Portafolio ($697, 5 group sessions and portfolio review), and Vector Privado ($1,497, 4 individual sessions) to the homepage at #vector. Diamond remains $3,995 with lifetime group accompaniment; One-on-One is $15,000.

## Source and deployment verification

Repository: jr231823-hue/2tr8de-trading-algoritmico, main ed41a157f98cad144918159aaca326f4953cef50.
The current 2tr8de.com HTML differs from main. This release preserves the live page as its base, including its copy and embedded portrait. Diagnostic, method, routes, ecosystem and about sections were compared byte-for-byte and remain unchanged from live.

GitHub's successful Pages check points to account 7fdd16f3444114d4e7e743f1237c258c; its pages.dev response matches main. Existing deployment records identify the custom-domain project as a separate direct-upload project under account c0a2cfadd72454fd98f040bbe48394ca, project 2tr8de-trading-algoritmico. The current Cloudflare credential returns 401; fresh authenticated confirmation of its domains and production deployment is still required. Do not assume merging this PR updates 2tr8de.com.

Live HTML SHA256 before changes: 6e23dc3ba5843ecfbedc8f99831f110e296a14f46e893a5153afc513eec7e1fd.

## Checkout

Existing Diamond link https://buy.stripe.com/aFa4gy4bEeoA4zUcLxeEo1M was opened and shows ARUM LLC, Diamond website, $3,995.00. Taxes are calculated by Stripe based on address. No purchase was made.
The three user-supplied Vector checkouts were verified in the browser on 2026-11-29. All show ARUM LLC and live payment mode:

- Vector: https://buy.stripe.com/28EdR84bEa8kgiCbHteEo25 — $297.00, “Vector (Black Friday 4 sesiones)”.
- Vector + Portafolio: https://buy.stripe.com/14A6oG7nQfsE8QafXJeEo26 — $697.00, “Vector + Portafolio (Black Friday 5 sesiones)”.
- Vector Privado: https://buy.stripe.com/9B67sK4bE80c2rM3aXeEo27 — $1,497.00, “Vector Privado (Black Friday 4 sesiones 1-1)”.

These links are now connected to the corresponding homepage cards. The Stripe product names still contain Black Friday and must be renamed in Stripe before the evergreen offer is complete. No checkout purchase was made. The visible checkout titles confirm session counts, but do not independently describe the portfolio review. One-on-One still lacks a verified checkout link and remains disabled.

## Validation

- Browser visual inspection at 390px and 1440px.
- 320px and 390px viewport checks: document width equals viewport width, cards stack in one column.
- 1440px: three Vector cards; recommended card highlighted; existing styling retained.
- #vector lands below header; every internal anchor resolves.
- Fixed mobile CTA points to #vector.
- Required prices/session counts checked; no Copy Trading, Black Friday or expiry offer text.
- Unrelated key sections match live HTML exactly; git diff --check passes.

## Status

Prepared and tested; not deployed to the custom domain. Authenticate Cloudflare, confirm custom domains and current production deployment, then deploy only index.html and _headers to the verified direct-upload project. Keep the previous production deployment available for rollback.
