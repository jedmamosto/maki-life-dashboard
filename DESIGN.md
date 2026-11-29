---
version: "alpha"
system_version: "1.0.0"
name: "Maki Care Sunlit Kitchen"
description: "Warm linen, single-accent design tokens for Maki Life Dashboard"
colors:
  primary: "#B3480F"
  primary-strong: "#8F390A"
  coat: "#E87A2E"
  neutral-bg: "#FAF4EA"
  neutral-surface: "#FFFDF9"
  neutral-subtle: "#F3EAD9"
  neutral-border: "#E3D6C7"
  neutral-control: "#8A7365"
  neutral-text: "#241914"
  neutral-secondary: "#57443A"
  neutral-muted: "#6E584C"
  status-safe: "#1F6E4A"
  status-due: "#A84A08"
  status-overdue: "#B83227"
  nose-accent: "#A83344"
typography:
  h1:
    fontFamily: "var(--font-nunito), ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  h2:
    fontFamily: "var(--font-nunito), ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "-0.01em"
  body:
    fontFamily: "var(--font-dm-sans), ui-sans-serif, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "normal"
rounded:
  sm: "8px"
  btn: "12px"
  card: "16px"
  sheet: "24px"
  pill: "9999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "20px"
  xl: "24px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "#FFFFFF"
    rounded: "{rounded.btn}"
    padding: "12px 16px"
  button-secondary:
    backgroundColor: "{colors.neutral-subtle}"
    textColor: "{colors.neutral-text}"
    rounded: "{rounded.btn}"
    padding: "12px 16px"
  card-surface:
    backgroundColor: "{colors.neutral-surface}"
    textColor: "{colors.neutral-text}"
    rounded: "{rounded.card}"
    padding: "16px"
---

# Maki Care Design System

<!-- impeccable:design-map -->
Name: Maki Care Sunlit Kitchen
Colors: primary #B3480F, primary-strong #8F390A, coat #E87A2E, neutral-bg #FAF4EA, neutral-surface #FFFDF9, neutral-subtle #F3EAD9, neutral-border #E3D6C7, neutral-control #8A7365, neutral-text #241914, neutral-secondary #57443A (+5 more in the frontmatter)
Fonts: var(--font-nunito) (h1, h2); var(--font-dm-sans) (body)
Spacing: xs 4px, sm 8px, md 16px, lg 20px, xl 24px
Radius: sm 8px, btn 12px, card 16px, sheet 24px, pill 9999px
Elevation:
- Hairline Depth: Prefer 1px hairline borders (--border-hairline) and subtle tonal fills over heavy shadows.
- Varied Radii Hierarchy: Sheets/modals 24px (--radius-sheet) -> Cards 16px (--radius-card) -> Buttons/inputs 12px (--radius-btn) -> Compact cells/tags 8px (--radius-sm) -> Badges/avatars 9999px (--radius-pill).
- Asymmetric Motion: Enter 180ms (--duration-enter), exit 100ms (--duration-exit), --ease-kitchen, respecting prefers-reduced-motion.
Full: .impeccable/design-full.md (read a section when you need its detail)
