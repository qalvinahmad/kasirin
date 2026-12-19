# Kasirin — All-in-one Store POS

![Kasirin promo](assets/promo/kasirin-promo.gif)

Kasirin is a point-of-sale and store management system for small Indonesian shops that sell more than one kind of thing. One cashier screen handles groceries, ornamental plants and coconuts, phone spare parts, bill payments / money transfers (PPOB) and phone repairs, with a second screen that customers can see.

**Live:** https://kasirin.biz.id  
**Status:** in production · v1.0.0 · source code is private (see [proof below](#source-code))

## Previews

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Features

- **Multi-category catalog**
  - Groceries with FIFO batches, expiry dates and per-batch cost price.
  - Plants and coconuts, with shrinkage / spoilage reporting.
  - Phone parts with brand, model, grade and a shelf **bin location** so staff can find them fast.
- **Cashier**
  - Barcode scanning by camera, USB scanner or typing.
  - Visual product matching from catalog photos, done entirely in the browser.
  - Retail and reseller price tiers.
  - Payment by cash, QRIS, bank transfer or store credit.
  - Two-copy thermal receipts.
- **Customer display.** A per-store buyer screen (token link plus an optional PIN) shows the cart and asks the customer to confirm the transfer recipient before the cashier sends money.
- **Store credit (kasbon).** A whitelist and credit limits per customer, with owner approval via WhatsApp / Telegram before the receipt prints.
- **PPOB and transfers.** Tiered admin fees by amount and destination bank; spreading across several e-wallet merchant accounts.
- **Phone repair flow in 3 stages**
  1. Intake, with a QR ticket.
  2. Repair work, using parts from bins and adding labour cost; in-house or sub-contractor technicians.
  3. Pickup and payment, with a warranty card.
- **Returns and buy-back**
  - Wrong-item returns go back to stock.
  - Defective items go to quarantine for a supplier claim.
  - Buying produce from farmers adds stock.
- **Supplier purchase orders, stock opname and daily reports**, including cash in/out and QRIS / bank reconciliation.
- **Roles.** Owner, branch manager, cashier, in-house technician and sub-contractor technician, each with its own permissions; PIN login with signed sessions and rate limiting.
- **Works on desktop, tablet and phone**, with a local offline mode.

## Tech stack

| Layer | Technology |
|---|---|
| Web app | React 19, TypeScript, Vite, Tailwind CSS v4, SCSS |
| Mobile | React Native + Expo |
| Backend (production) | Serverless functions on Neon Postgres (Hono) |
| Alternative backends | Go HTTP server · Supabase Edge Functions + Postgres RLS |
| Payments (optional) | Xendit QRIS, Flip, BCA API, Stripe; simulated mode when no keys are set |
| Notifications | WhatsApp (Fonnte), Telegram Bot API |
| Hosting | Vercel |

## Screenshots

These are real screenshots of the app running locally with the demo seed data. Product photos come from Unsplash.

| Desktop | |
|---|---|
| ![](assets/screenshots/d-01-login.png) Login with PIN | ![](assets/screenshots/d-02-kasir.png) Cashier |
| ![](assets/screenshots/d-10-cart.png) Cart | ![](assets/screenshots/d-11-layar.png) Customer display |
| ![](assets/screenshots/d-03-ppob.png) PPOB & transfers | ![](assets/screenshots/d-04-servis-hp.png) Phone repairs |
| ![](assets/screenshots/d-05-retur-beli.png) Returns & buy-back | ![](assets/screenshots/d-06-pembelian.png) Supplier PO |
| ![](assets/screenshots/d-07-opname.png) Stock opname | ![](assets/screenshots/d-08-laporan.png) Reports |
| ![](assets/screenshots/d-09-tampilan.png) Appearance settings | ![](assets/screenshots/t-01-kasir.png) Tablet |

| Phone | | |
|---|---|---|
| ![](assets/screenshots/m-01-kasir.png) | ![](assets/screenshots/m-02-servis.png) | ![](assets/screenshots/m-03-laporan.png) |

## Source code

The source code is kept in a private repository. This screenshot of the private repository on GitHub was taken by the owner:

![Private repository](assets/source/private-repo.png)

---

© Alvin Ahmad. Showcase only: the images in this repository may not be reused without permission.
