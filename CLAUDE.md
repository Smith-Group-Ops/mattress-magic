# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Mattress Magic storefront: a React 19 + TypeScript + Vite + Tailwind v4 single-page app. It is one of several near-identical storefront clones (copa, mattress2go, curlys-furniture, mcusa, mattress-magic) that differ mainly by `.env`, `src/constants.ts` and assets. A shared change usually has to be applied to each clone, or the divergence justified. The workspace-level notes live in the parent `smith-marketing-group/CLAUDE.md`. This clone uses the gold brand colours (`copa-gold-*` classes) and is the master copy of the legal wording.

## Commands

```bash
npm install
npm run dev       # Vite dev server
npm run build     # tsc -b && vite build -> dist/
npm run lint      # eslint .
```

## Architecture

- Routing is client-side in `src/App.tsx` (`react-router-dom`); pages in `src/pages/`, reusable UI in `src/components/`. `@` is aliased to `src/`.
- `src/constants.ts` holds `SITE_NAME`, `STORE_INFO` (address, phone and email from env with fallbacks), nav links and `FOOTER_LINKS`.
- `src/apiClient.ts` is an axios instance using `VITE_API_BASE_URL` and the `X-Store-Key` header from `VITE_APP_STORE_KEY`; this is how the site authenticates to the `admin/` API as this tenant store. `VITE_APP_STORE_ID` is sent as `store_id` by the contact form (`POST /inquiries`, with reCAPTCHA v3 from `VITE_APP_RECAPTCHA_SITE_KEY`).
- Needs its own `.env` copied from `.env.example`. The seasonal promo pop-up (GS-147) is configured there too (see the comments in `.env.example`).

## Legal pages (master copy)

`/privacy-policy` (`PrivacyPolicyPage.tsx`) and `/terms` (`TermsPage.tsx`) render through `src/components/LegalDocument.tsx`. The wording is the shared Mattress Rx text for all five stores, including the SMS terms and opt-out rules the A2P campaign relies on. Edit it here first, then mirror it into copa, mattress2go, curlys-furniture and mcusa.

Unlike the other four clones, this copy still has the Mattress Rx contact block and the HELP number hard-coded in `LegalDocument.tsx` and the two pages (Mattress Rx, 8455 S Emerald Dr, Tempe, (480) 705-0700); the others read `SITE_NAME` and `STORE_INFO` instead. Keep that difference in mind when copying changes across. Footer links (`FOOTER_LINKS`) use the labels "Privacy Policy" and "Terms & Conditions". `public/sitemap.xml` lists `/privacy-policy` but not `/terms`.

## Seasonal promo pop-up

`src/components/PromoPopup.tsx` (mounted in `Layout.tsx`) reads its copy from `src/constants/promo.ts` (`PROMO`: eyebrow, headline, `startsAt`/`endsAt`, `delayMs`, two offers with prices and button routes). Homepage (`/`) only, shown on every homepage visit after `delayMs`; closing it hides it until the next homepage load. It shows with `?promo=preview` (remembered for the tab session, ignores dates) or when `VITE_PROMO_ENABLED=true` and now is inside the date window. Current campaign: **Christmas Sale / Christmas Specials** (renamed from Black Friday in Dec 2026, GS-147); button links go to the `...-christmas-special` (Cool Lux) and `...-christmas-combo` (Eclipse Ice) product pages; product names, descriptions and slugs live in the `admin/` database, so a rename there means updating `ctaHref` in `promo.ts`. The CTA fires the `VITE_GOOGLE_ADS_LABEL_PROMO` conversion through `src/lib/googleAds.ts`. Same component and config shape in all five storefronts.
