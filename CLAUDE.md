# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Marketing/landing site for **SlateOne** (slateone.studio) — production infrastructure SaaS for film & TV. Vite + React 19 + TypeScript single-page app, deployed on Vercel. The actual product lives elsewhere (app.slateone.studio); this repo is the landing page plus its lead-capture backend (Supabase).

## Commands

```bash
npm run dev      # dev server on port 3000 (host 0.0.0.0)
npm run build    # vite build → dist/
npm run preview  # preview the production build
```

There are no tests and no linter configured.

Requires `.env.local` with `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. (The `GEMINI_API_KEY` references in `vite.config.ts` and the README are vestigial from the app's AI Studio origin — unused.)

## Architecture

**No router.** `App.tsx` switches between views via the `AppState` enum in `types.ts` (LANDING / PRIVACY_POLICY / TERMS_OF_SERVICE / FAQ). The landing page is a vertical stack of section components rendered in order: `Hero → IndustryReality → OperatingLayer → BuiltFor → Pricing → Footer`. Several components in `components/` (Agitation, Features, SeeItInAction, StrategicClose, Founder, Survey) are from earlier page iterations and are not currently mounted — check `App.tsx` before assuming a component is live.

**Tailwind is loaded via CDN, not a build step.** It is configured in an inline `<script>` in `index.html` (only the `sans` = Inter font is extended; components otherwise use stock Tailwind colors, mainly `slate` and `amber`). There is no `tailwind.config.js` — theme changes go in `index.html`.

**Keep the `business-profile-verification` meta tag in `index.html`'s `<head>`.** It verifies ownership of slateone.studio with an external service.

**All data access is in `lib/supabase.ts`.** Two Supabase tables:
- `waitlist` — email signup + post-signup survey fields; duplicate emails surface as error code `23505` → `already_registered`. Only the unmounted `StrategicClose` and `Survey` components write to it.
- `payment_leads` — conversion funnel tracking with status flow `intent → redirected → completed | abandoned` and a generated `tracking_id` (`sl_<timestamp>_<rand>`). `Pricing` → `TierSelectionModal` → `createPricingLead` captures the email (best-effort), then redirects to app signup with `plan` (`tier_1` Project / `tier_2` Studio 3, 6, 12) and `billing_period`. Prices are in ZAR and hardcoded in `Pricing.tsx`, `TierSelectionModal.tsx` and `lib/supabase.ts` — change all three together.

**Supabase backend** (`supabase/`):
- `functions/send-waitlist-confirmation/` — Deno edge function that sends persona-based confirmation emails via Resend (professional/student/other, chosen from the survey `role`). Invoked from `lib/supabase.ts` after survey completion; email failure is intentionally non-blocking.
- `migrations/` — plain SQL files, applied manually (no CLI migration state in repo).
- The two `send-waitlist-confirmation-email-template*.ts` files at the repo root are working copies of the edge function for editing/staging — the deployed source of truth is `supabase/functions/send-waitlist-confirmation/index.ts`.

## Docs

`docs/` contains implementation plans and the canonical marketing copy reference (`marketing-reference.md` — brand voice, positioning, messaging). Consult it before changing landing-page copy. `docs/changelog/` records significant product decisions (e.g. the 2026-04 pricing simplification).
