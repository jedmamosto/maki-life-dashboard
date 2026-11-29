# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Daily helper (Ate)**: Logs meals, litter cleans, and supplies on a phone with one tap. Needs plain English, large touch targets, and zero login friction.
- **Family (Mom, Dad)**: Helps with daily care and optional weekly out-of-room play. Sets up phones before trips.
- **Remote owner (Jed)**: Checks Maki's status across timezones, reviews 14-day compliance, sends Messenger nudges, and manages PIN-locked household settings.

## Product Purpose

- **Mission**: Give every caregiver a calm, 1-tap daily board and give the remote owner instant peace of mind when traveling across timezones.
- **Problem**: Family chat threads bury whether Maki was fed or the litter box was cleaned, causing worry and repeated check-in messages.
- **Success Criteria**: Caregivers log a meal in under 3 seconds; owner confirms today's status in one glance.

## Positioning

Single-household, passwordless, Manila-anchored (`Asia/Manila`) installable Home Screen PWA for daily cat care coordination across timezones—never a multi-tenant pet-sitting marketplace.

## Operating Context

- **Environment**: Mobile phone in a sunlit kitchen (Ate and family) and desktop/mobile across timezones (Jed).
- **Installation**: Installable Home Screen PWA opened outside Messenger WebView so push alerts work reliably.
- **Routines**: Daily meal counter, 48-hour litter box cycle, supply level checks, optional weekly play, and Messenger nudges.

## Capabilities and Constraints

- Single-household secret-link access (`/h/[token]`); no passwords or user accounts.
- Owner settings (`/h/[token]/settings`) gated by a 4-digit PIN.
- All user-facing copy in CEFR A2 plain English, active voice, under 20 words per sentence, Sentence case, zero unicode emojis, and zero blame/guilt wording.
- Explicit Empty, Loading, Error, Partial, and Ideal states with recovery actions.

## Brand Commitments

- **Name**: Maki Care.
- **Personality**: Warm, calm, domestic, and reassuring—like a sunlit kitchen checklist, never clinical or scolding.
- **Anti-references**:
  - MUST NOT use unicode emojis, raw icon fonts, or Title Case / ALL-CAPS shouting.
  - MUST NOT use guilt or blame phrasing ("forgot", "neglect", "trapped").
  - MUST NOT crowd a viewport with competing focal cards or heavy drop shadows.
  - MUST NOT default to dark mode without sunlit-room contrast verification.

## Evidence on Hand

- Real cat photos in `public/maki/` (`maki-portrait.jpg`, `maki-cozy.jpg`).
- Live care, supply, and play logs in the household database with 14-day owner compliance history.
- No fabricated testimonials, third-party reviews, or external benchmarks.

## Product Principles

1. **One Clear Next Action**: Highlight at most one focal care card per viewport.
2. **Sunlit Warmth Over Noise**: Keep 90%+ of the canvas in warm linen neutrals; reserve orange tabby accent for primary actions.
3. **Resilient 5-State Clarity**: Explicitly handle Empty, Loading, Error, Partial, and Ideal states with recovery actions.
4. **Zero-Friction Phone Ergonomics**: Maintain `>= 44px` secondary targets and `>= 56px` primary CTAs.

## Accessibility & Inclusion

- **Target Standard**: WCAG 2.1 Level AA across all routes (`4.5:1` body text contrast, `3:1` UI controls).
- **Accommodations**: Full keyboard focus rings (`--ring-focus`), native `<dialog>` focus containment, `rem` typography, and `prefers-reduced-motion` support.
