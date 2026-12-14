# Backlog

Working list of features, iterations, and cleanup still to do on the landing site
(and the handoff items the app repo owes us). Not prioritized — add/reorder as needed.

## Pricing & billing

Current offer: Project (R2,250 per breakdown) and Studio, prepaid for 3 months
(R5,500, 1 seat), 6 months (R9,500, 2 seats) or 12 months (R18,500, 3 seats).
Extra seats are R250/month, charged flat per term (R750 / R1,500 / R3,000).

- [ ] **App-repo: wire up PayFast billing for the three Studio terms**, including
  renewal and the flat extra-seat charge per term.
  `docs/pricing-model-change-spec.md` §6 still describes the old annual-only form.
- [ ] **App-repo: handle the `billing_period` query param**
  (`3month|6month|annual`, see `lib/supabase.ts::createPricingLead`). Confirm
  `/api/auth/set-plan` (or whatever reads the query string) persists it and that
  checkout charges the matching amount.
- [ ] **App-repo: widen `profiles.subscription_plan` CHECK constraint.** Needs
  `tier_1_pay_per_breakdown` and `tier_2_team` (ids per the `lib/supabase.ts`
  comment; older notes say `tier_2_annual_team`, so confirm which the app uses).
- [ ] Enforce Project (Tier 1) team-feature exclusions server-side (invites,
  department workspaces, cross-department threads, item tracking, access control),
  flagged in the 2026-07-16 changelog as still outstanding on the app side.

## Legal / compliance copy

- [ ] **Check the cancellation and renewal promise.** TOS §6.2 and the FAQ page say
  Studio plans renew automatically and can be cancelled at any time. A July draft
  note in `docs/landing-faq.md` says the app had no self-serve cancel and that
  renewals were charged manually. Confirm how it works today.
- [ ] Refund/cancellation policy referenced in TOS §6.4 ("Refund Policy"): confirm
  this policy exists somewhere linkable, or write it.
- [ ] TOS §6.3 says "third-party payment provider" while the FAQ names PayFast.
  Confirm whether the TOS should name it too.
- [x] Delete the stale standalone terms file in `public/` (old plan names). The
  in-app terms (`components/TermsOfService.tsx`) are the only copy now.

## FAQ page

The page is built (`components/FAQ.tsx`, `AppState.FAQ`), so these are claims it
already makes that still need a product-owner or legal check.
- [ ] Script formats (says PDF and `.fdx`, not Fountain)
- [ ] Turnaround time (says a 100-page script typically takes 10-15 minutes)
- [ ] Team roles and permissions (says Viewer/Member/Admin/Owner)
- [ ] Payment methods (says PayFast: cards, Instant EFT, SnapScan, Zapper)
- [ ] No free trial: confirm this stays final
- [ ] Security, data and model-training claims (highest risk to get wrong, needs
  legal/infra sign-off; re-check Google's Gemini API terms periodically)
- [ ] Confirm `hello@slateone.studio` is monitored as the support contact

## Legacy code cleanup

- [ ] Six components are built but not mounted anywhere in `App.tsx`: `Agitation`,
  `Features`, `Founder`, `SeeItInAction`, `StrategicClose`, `Survey`. Decide per
  component: re-integrate into the landing page, or delete.
- [ ] `vite.config.ts` / README still reference a vestigial `GEMINI_API_KEY` from the
  AI Studio origin — confirm nothing depends on it and remove the references.
- [x] Update `CLAUDE.md`'s architecture note to match the current pricing flow.

## Marketing / content

- [ ] **Update pricing in the sales docs before sharing externally:**
  `docs/pitch-deck.md`, `docs/pitch-deck-design-brief.md`,
  `docs/SlateOne_Pitch_Deck_v1.html` / `.pdf` and
  `docs/app-repo-handoff-pricing.md` use "Pay-Per-Breakdown" / "Team License" and
  old prices (PDF not checked separately).
- [ ] **Install the Meta Pixel on slateone.studio.** Blocked on the Pixel ID from
  Events Manager (Business Manager → Events Manager → Data Sources) — the Ad
  Account ID (`206300442416906`) is a different object and won't work. User is
  currently sorting out the Meta ad accounts; once the Pixel ID is in hand, drop
  the base pixel snippet into `index.html` (no other integration work needed).

## Engineering / infra

- [ ] No test suite and no linter configured (per `CLAUDE.md`) — consider adding at
  least a lint pass before this grows further; pricing logic (billing period math,
  tier gating) is exactly the kind of thing worth a regression test.
- [ ] `npm run build` warns the main JS chunk is >500 kB — consider code-splitting
  (e.g. dynamic import for legal document pages, which aren't needed on first paint).
