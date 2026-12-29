# Interactive B2B Product Catalogue — Pilot (portfolio demo)

A working pilot of an interactive B2B product catalogue: search, filters, product photos and specs,
warehouse-specific pricing behind a sign-in, lot and seasonal sale pricing, and quote/order requests.

- All prices are **samples**. Company details are withheld.
- Each warehouse's prices are encrypted with its own access code (AES-GCM, PBKDF2), so one warehouse
  can't see another's prices. Test codes are shown on the sign-in screen.
- Built with Claude (AI). No AI runs for visitors: every price and spec comes from the catalogue data.
