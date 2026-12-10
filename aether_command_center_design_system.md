---
name: "Aether Forest Command"
description: "A dark-mode forest-slate and electric-lime personal command center design system with tonal bento layering and crisp technical telemetry."
---

## Overview

Aether Forest Command is built for **Aether Command Center**, a personal daily workspace for Mzamo in Brackenfell, Cape Town. The interface balances calm focus with high-signal telemetry: deep forest-slate surfaces prevent eye strain at night while electric-lime primary actions and subtle violet secondary accents surface active workflows, live media, and urgent reminders without visual noise.

- **Style:** Soft Bento + Tonal Layering — rounded 16px modular cards separated by stepped dark forest-slate surfaces and subtle 1px hairline borders, avoiding heavy drop shadows or neon glow clutter.
- **Audience & Context:** A solo builder and designer managing daily sprints, health metrics, smart home controls, messages, and local news from one desktop cockpit.

## Colors

The palette pairs a deep forest-slate neutral ground (`#0F1511`) with an electric-lime primary (`#9EE939`) for active workflows and primary calls to action, and a muted violet secondary (`#DDB7FF`) for media, focus sessions, and contextual highlights. Semantic status tokens (`success`, `warning`, `error`) are reserved strictly for live status indicators and state badges.

```yaml
colors:
  primary: "#9EE939"
  on-primary: "#1F3700"
  primary-container: "#84CC16"
  on-primary-container: "#315200"
  secondary: "#DDB7FF"
  on-secondary: "#490080"
  secondary-container: "#6F00BE"
  on-secondary-container: "#D6A9FF"
  tertiary: "#FFC1F9"
  on-tertiary: "#5A005F"
  success: "#4ADE80"
  on-success: "#052E16"
  warning: "#FBBF24"
  on-warning: "#451A03"
  error: "#FFB4AB"
  on-error: "#690005"
  error-container: "#93000A"
  on-error-container: "#FFDAD6"
  background: "#0F1511"
  on-background: "#DEE4DD"
  surface: "#0F1511"
  surface-container-lowest: "#0A100C"
  surface-container-low: "#171D19"
  surface-container: "#1B211D"
  surface-container-high: "#252B27"
  surface-container-highest: "#303631"
  on-surface: "#DEE4DD"
  surface-variant: "#424936"
  on-surface-variant: "#C1CAB0"
  outline: "#8B947D"
  outline-variant: "#424936"
```

## Typography

A three-family pairing keeps hierarchy effortless: **Plus Jakarta Sans** for welcoming headers and card titles, **Instrument Sans** for scannable body copy and controls, and **Source Code Pro** for clocks, weather telemetry, step counts, and tabular metrics. All numeric readouts use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-lg:
    fontFamily: "Source Code Pro"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.5px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop uses a slim 64px left navigation rail (`surface-container-lowest`) paired with a fluid 12-column bento workspace (`max-w-[1440px]`). A strict 4px/8px grid keeps internal widget padding (`16px`–`20px`) distinct from outer bento gaps (`16px`) and page margins (`24px`). On mobile viewports, the rail collapses to a bottom dock and multi-column bento rows stack to a single column.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 20px
  page-margin: 24px
  section: 32px
```

## Elevation & Depth

Hierarchy relies on **Tonal Layering** combined with subtle 1px hairline borders (`outline-variant` at low opacity). The base canvas sits at `surface` (`#0F1511`), navigation rails sit recessed at `surface-container-lowest` (`#0A100C`), primary widget cards sit at `surface-container` (`#1B211D`), and interactive sub-cards or inputs step up to `surface-container-high` (`#252B27`). Drop shadows are avoided except on floating command palettes or modals.

## Shapes

Soft Bento geometry uses `16px` (`lg`) corners on outer widget cards, `10px` (`md`) corners on nested sub-cards and inputs, `8px` (`DEFAULT`) on buttons, and `9999px` (`full`) on status pills, filter chips, and icon rail indicators.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 10px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and immediate. Button presses, status cycles, and tab switches complete in `120ms` (`ease-out`), while command palette overlays enter in `200ms`. Only `transform`, `opacity`, and color properties animate; layout properties never transition.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 140ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Calm, direct, and personal — written for Mzamo's daily workflow without corporate jargon or hype.
- **Capitalisation:** Sentence case for tasks, messages, and news summaries; short title case for widget headers (`Daily Tasks`, `Live News Brief`, `Focus Timer`).
- **Action labels:** Concrete verb phrases (`Add Activity`, `Start Focus`, `Refresh Brief`, `Send Reply`).
- **Numbers & time:** 24-hour SAST timestamps (`00:16:38`, `20:45`), metric units (`25°C`, `4 km/h`, `1,750 ml`), and comma-separated counts (`7,420`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
