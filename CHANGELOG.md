# Changelog

## 0.13.0

### Minor Changes

- [#53](https://github.com/scottlinddk/ui/pull/53) [`ee48794`](https://github.com/scottlinddk/ui/commit/ee48794df1354e45535aaa5f5a818471ec17b25f) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Add the opt-in Sleep theme (`@scttlnd/ui/themes/sleep.css`): deep petrol night surfaces, cream ink and coral dawn actions, with a warm morning palette as the light default. Set `data-fds-mode="dark"` for the night palette. It also exposes decorative `--fds-brand-sky`, `--fds-brand-gradient-night` and `--fds-brand-stripe-dawn` fields. Existing themes are unchanged.

### Patch Changes

- [#49](https://github.com/scottlinddk/ui/pull/49) [`2ec0741`](https://github.com/scottlinddk/ui/commit/2ec07415ec1c9c7b8f22bab878a3d0b2f469ef97) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Repository tooling only: add a `website-theme` agent skill (`.claude/skills/website-theme/SKILL.md`) describing how to turn a website's look and feel into a new opt-in theme. No change to published styles or components.

## 0.12.0

### Minor Changes

- [#47](https://github.com/scottlinddk/ui/pull/47) [`4a96e7f`](https://github.com/scottlinddk/ui/commit/4a96e7f4c3e714f0c9e0bd8d3a09ed245c0e9e2f) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Exclusive theme: add champagne, cobalt, satin and pearl brand gradients (`--fds-brand-gradient-*`), a themed page background (`--fds-page-background-image`: pearl in light, navy satin in dark), gradient `Meter`/`Progress` fills and `Metric` tiles. Apply the page gradient with `background-image: var(--fds-page-background-image, none)` on `body`. Other themes are unchanged.

## 0.11.0

### Minor Changes

- [#45](https://github.com/scottlinddk/ui/pull/45) [`35b176a`](https://github.com/scottlinddk/ui/commit/35b176acbeb628a8aaf1a48fc56ecd848d4517ff) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Add the opt-in `Exclusive` theme (`@scttlnd/ui/themes/exclusive.css`): a restrained boutique-retail look with a cool off-white page, white panels, square ink buttons, muted gold and deep navy brand colours, and a midnight-navy dark mode via `data-fds-mode="dark"`. Existing themes are unchanged.

## 0.10.1

### Patch Changes

- [#43](https://github.com/scottlinddk/ui/pull/43) [`09b0ee3`](https://github.com/scottlinddk/ui/commit/09b0ee3392bf5dca74e6f999d70301a3bbe20b1a) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Showcase: make headings and descriptions generic instead of finance-specific. No component or token changes.

- [#43](https://github.com/scottlinddk/ui/pull/43) [`bd27d54`](https://github.com/scottlinddk/ui/commit/bd27d546ff5548f8247414f5e1bf80b9cb5bde79) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Showcase: mobile no longer hides content that desktop shows (live-preview indicator, status badge, footer tagline, "Meet the building blocks" link text). Adds an e2e check that fails if mobile hides anything desktop shows. No component or token changes.

- [#43](https://github.com/scottlinddk/ui/pull/43) [`1d56014`](https://github.com/scottlinddk/ui/commit/1d56014bfdedbb3dcdf2ec0f1b073d3948c8fb56) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Showcase: the live preview is now a composed, generic workspace (metrics, meters, team list, project table, searchable activity feed, and a fuller settings form) built only from the package's own primitives. No component or token changes.

## 0.10.0

### Minor Changes

- [#41](https://github.com/scottlinddk/ui/pull/41) [`c99b3c3`](https://github.com/scottlinddk/ui/commit/c99b3c30cde6cebb4d89a6ee7920d86bd844ba64) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Add the anchored components, still with no new dependencies: `Popover`, `Tooltip`, `HoverCard`, `DropdownMenu` (items, checkbox items, label, separator), `ContextMenu`, `Combobox`, `SelectMenu`, `Calendar` and `DatePicker`. Floating surfaces use the native Popover API (top layer, so no portals, z-index or theme-scoping problems) with a small built-in placement helper that flips and stays inside the viewport. `Calendar` takes and returns `Date`, week starts Monday, `locale` and disabled days come from the app; `DatePicker` always allows typed entry and exchanges ISO `YYYY-MM-DD` strings (pass `formatValue`/`parseValue` for a local display format). The existing `Menu` and native `Select` are unchanged. CSS is one more file inside `@layer fds`.

- [#41](https://github.com/scottlinddk/ui/pull/41) [`c99b3c3`](https://github.com/scottlinddk/ui/commit/c99b3c30cde6cebb4d89a6ee7920d86bd844ba64) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Add 26 components following the shadcn/ui set and API shape, with no new dependencies: `Separator`, `Spinner`, `Kbd`/`KbdGroup`, `Label`, `ButtonGroup`, `InputGroup`/`InputGroupAddon`, `Item*`, `Breadcrumb*`, `Pagination*`, `Progress`, `ScrollArea`, `Collapsible`, `Accordion`/`AccordionItem`, `Avatar`/`AvatarGroup`, `Checkbox`, `FieldSet`, `RadioGroup`/`Radio`, `Switch`, `Toggle`/`ToggleGroup`, `Slider`, `InputOTP` and `Tabs*`. Interactive ones carry `"use client"`; the rest stay server-compatible. Every component is its own build entry (derived from `src/components`), and `npm run test:package` now fails if a component pulls in another or has top-level side effects. New CSS is in three additional files inside `@layer fds`, using existing `--fds-*` tokens only.

## 0.9.0

### Minor Changes

- [#38](https://github.com/scottlinddk/ui/pull/38) [`81f884c`](https://github.com/scottlinddk/ui/commit/81f884c5e3447cb14994e8f10407b2bef2ed2bf8) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Add three opt-in themes in light and dark (`data-fds-mode="dark"`): `@scttlnd/ui/themes/boligdata.css` (copper and ink on sage-neutral surfaces), `@scttlnd/ui/themes/tredjekort.css` (survey-blue drafting palette on paper) and `@scttlnd/ui/themes/orbit.css` (the Ember preset with pill buttons and large radii). Each exposes `--fds-brand-*` fields and font stacks. Existing themes are unchanged.

- [#40](https://github.com/scottlinddk/ui/pull/40) [`7249132`](https://github.com/scottlinddk/ui/commit/7249132882460427e0a57c07547272ebc1059718) Thanks [@scottlinddk](https://github.com/scottlinddk)! - VISIBLE CHANGE: add `Dialog`, `Sheet` and `AlertDialog`, built on the native `<dialog>` element with no new dependency. They are controlled (`open` / `onOpenChange`), return focus to the trigger, close on Escape and backdrop press, lock page scroll without JavaScript, support nested sheets, and animate in and out (removed under reduced motion). `AlertDialog` focuses Cancel, not the confirm button, and ignores backdrop presses. `Button` gains a `danger` variant using `--fds-danger` / `--fds-on-danger`. Existing exports and tokens are unchanged; no migration is needed. The new `Dialog` module is a client module (`"use client"`).

## 0.8.0

### Minor Changes

- [#36](https://github.com/scottlinddk/ui/pull/36) [`48d19bf`](https://github.com/scottlinddk/ui/commit/48d19bf684dfcb5a40d8faf798fdf9240d6a6d3c) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Add the opt-in Caffeine theme (`@scttlnd/ui/themes/caffeine.css`): the espresso and cream CV palette from scottlinddk/cv in light and dark (`data-fds-mode="dark"`), with Geist and Instrument Serif font stacks and `--fds-brand-*` espresso, roast, mocha, cream and peach fields. Existing themes are unchanged.

## 0.7.0

### Minor Changes

- [#34](https://github.com/scottlinddk/ui/pull/34) [`ef5bdf7`](https://github.com/scottlinddk/ui/commit/ef5bdf70fabad956cf293044d262ffce9d940d55) Thanks [@scottlinddk](https://github.com/scottlinddk)! - VISIBLE CHANGE: add Skeleton, SkeletonText, SkeletonGroup, Toast, ToastRegion and Table primitives (Table, TableHead, TableBody, TableRow, TableCell, TableHeaderCell) with sticky headers, 48px/32px rows and tabular numerals. New motion tokens (`--fds-duration-enter/exit/slow`, `--fds-ease-emphasized/decelerate/accelerate`) go to 0s under reduced motion, and `--fds-sticky-offset` (default 0px) sets root `scroll-padding-top` so focus is not hidden behind sticky chrome. Badge, notice, meter, segmented meter, button and focus rings gain forced-colors rules, and Nuance panels fall back to opaque surfaces under `prefers-reduced-transparency` or `prefers-contrast: more`. Existing tokens and exports are unchanged; no migration is required.

## 0.6.0

### Minor Changes

- [#30](https://github.com/scottlinddk/ui/pull/30) [`bfe7665`](https://github.com/scottlinddk/ui/commit/bfe7665b3ce9ae30b627cf7a1639523da252e925) Thanks [@scottlinddk](https://github.com/scottlinddk)! - VISIBLE CHANGE: add an opt-in Classic theme, `@scttlnd/ui/themes/classic.css`, derived from the Running editorial design system. It has warm Dawn (light) and Night (`data-fds-mode="dark"`) palettes, an ember accent, brick/olive/amber `--fds-brand-*` fields and Geist / Instrument Serif font stacks. Existing themes and the Studio default are unchanged; import classic.css after styles.css to adopt it.

- [#32](https://github.com/scottlinddk/ui/pull/32) [`95b3892`](https://github.com/scottlinddk/ui/commit/95b3892960084b613559acef5aee100d48e99d87) Thanks [@scottlinddk](https://github.com/scottlinddk)! - VISIBLE CHANGE: add an opt-in Nuance theme, `@scttlnd/ui/themes/nuance.css`, based on the nuance app's Solskin (light) and Aften (`data-fds-mode="dark"`) palettes: cream canvas, teal accent, coral and sun `--fds-brand-*` fields, rounded radii and Figtree / Fraunces font stacks. Existing themes and the Studio default are unchanged; import nuance.css after styles.css to adopt it.

- [#33](https://github.com/scottlinddk/ui/pull/33) [`bc1233c`](https://github.com/scottlinddk/ui/commit/bc1233c87c46ea41d8f990c634d85acbc943f44e) Thanks [@scottlinddk](https://github.com/scottlinddk)! - BREAKING: the package is renamed from `@scttlnd/fintech-design-system` to `@scttlnd/ui` because it now serves multiple products and themes in any domain. Exports, `--fds-*` tokens, `data-fds-*` attributes and theme files are unchanged. Migrate by replacing the dependency name in package.json and every `@scttlnd/fintech-design-system` import path (including `/styles.css` and `/themes/*.css`) with `@scttlnd/ui`; the old package is deprecated and receives no further releases.

## 0.5.0

### Minor Changes

- [#27](https://github.com/scottlinddk/fintech-design-system/pull/27) [`a267e98`](https://github.com/scottlinddk/fintech-design-system/commit/a267e98b5c4f0082909232ba538a9a5b21089127) Thanks [@scottlinddk](https://github.com/scottlinddk)! - VISIBLE CHANGE: Add an opt-in Studio theme with forest, sage, and restrained lime accents, light and dark modes, flat panels, and semantic status colors. Redesign the showcase with a spacious, bordered layout, live component examples, theme switching, and token inspection. Existing Funder, Investor, and Portare theme values are unchanged. Import `themes/studio.css` and set `data-fds-theme="studio"` on the root to adopt it; add `data-fds-mode="dark"` for dark mode.

- [#29](https://github.com/scottlinddk/fintech-design-system/pull/29) [`e4b6fd0`](https://github.com/scottlinddk/fintech-design-system/commit/e4b6fd0bd8ffb50987abfa875a01dba67a0a7d7d) Thanks [@scottlinddk](https://github.com/scottlinddk)! - VISIBLE CHANGE: Make Studio the default when consumers import styles.css, including flat panels and light/dark mode without an extra stylesheet or theme attribute. Preserve explicit Funder, Investor and Portare imports, including the dark values previously inherited from the base palette. Consumers previously relying on styles.css alone can add themes/funder.css after it to keep the former implicit dark appearance. Existing product-theme consumers need no changes.

## 0.4.0

### Minor Changes

- Release the changes merged into main with the default minor version bump. Review [the source commit](https://github.com/scottlinddk/fintech-design-system/commit/f5f28444c73fceb422d16b4df730dc64aa0f4d4d) and verify affected consumers before upgrading.

## 0.3.0

### Minor Changes

- [#16](https://github.com/scottlinddk/fintech-design-system/pull/16) [`eba8f5f`](https://github.com/scottlinddk/fintech-design-system/commit/eba8f5f1694ca5ce54ca6e2601a1e551489f8f49) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Build separate ESM component modules and declarations while preserving the flat named exports and existing CSS entry points. Add `"use client"` to Button, Field/native controls, Menu and Panel only; the root barrel and Badge remain server-compatible. Add packed-package Next.js App Router verification and a Badge-only bundle budget. Consumer callbacks and Field render functions still need a client component.

- [#19](https://github.com/scottlinddk/fintech-design-system/pull/19) [`272895b`](https://github.com/scottlinddk/fintech-design-system/commit/272895b4496919167a494b7782c166bcae82670e) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Add grain surfaces, on by default: every `Panel` gets a hairline border, a soft two-colour glow and fine film grain, which changes its appearance in all themes. Opt out with `data-fds-grain="off"` on the element or any ancestor (for example `<html>`). Also adds explicit `fds-grain` modifiers (`--warm`, `--subtle`, `--hero`), saturated `--vivid` colour fields (`--teal`, `--green`, `--ember`) with an `fds-grain__stage` inset, flat `fds-cells` and an `fds-code` chip. Styles ship in `styles.css`; colours derive from the active theme and adapt to light and dark. Review consumers visually before upgrading.

- [#13](https://github.com/scottlinddk/fintech-design-system/pull/13) [`7ad509b`](https://github.com/scottlinddk/fintech-design-system/commit/7ad509be4333991ceb223fc5f74a83418bb743fc) Thanks [@scottlinddk](https://github.com/scottlinddk)! - VISIBLE CHANGE: Button minimum height is now 44px (touch target) in every theme.

  Add spacing, typography, control sizing, focus, elevation, overlay, layer, motion, on-status and chart tokens in every theme without changing existing token values. Use the new focus, motion and popover elevation tokens. Reduced motion sets duration tokens to zero. Portare remains a proposed light theme; automated checks cover text, focus/chart marks and solid danger/success contrast.

  The showcase consumes the new spacing and type tokens and preserves safe-area padding on mobile.

- [#17](https://github.com/scottlinddk/fintech-design-system/pull/17) [`dcb60cc`](https://github.com/scottlinddk/fintech-design-system/commit/dcb60cc3443392655d2dddd949a36599d61ab72b) Thanks [@scottlinddk](https://github.com/scottlinddk)! - CASCADE BEHAVIOUR CHANGE: wrap all package tokens, themes and component rules in the named `fds` CSS cascade layer. Normal unlayered consumer CSS now overrides package CSS even when it appears earlier or has lower specificity. Review consumer resets, token overrides and focus styles before upgrading. Existing selectors and token values are unchanged. Consumers using layers can declare their order, for example `@layer reset, fds, app;`.

  This is breaking for consumers; it ships as a minor only because the package is pre-1.0 (0.x minors may break). Requires browsers with CSS cascade layers (Chrome/Edge 99+, Firefox 97+, Safari 15.4+); older browsers ignore the whole stylesheet.

### Patch Changes

- [#24](https://github.com/scottlinddk/fintech-design-system/pull/24) [`549d42e`](https://github.com/scottlinddk/fintech-design-system/commit/549d42e2a23444f6ec9da35ce0aae50fa5a1bf85) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Grain is now strictly background: inside grain surfaces (every `Panel` by default), badges, notices and the disabled states of buttons and form controls are opaque, so the grain no longer shows through them. Appearance on a flat panel (`data-fds-grain="off"`) is unchanged.

- [#15](https://github.com/scottlinddk/fintech-design-system/pull/15) [`00dfcdb`](https://github.com/scottlinddk/fintech-design-system/commit/00dfcdba38fde3a61c1e314b660a9864217792f8) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Add DOM interaction and axe accessibility coverage for existing Button, Field and Menu, retaining static-markup tests. Add all-theme desktop and 375px mobile browser checks and visual snapshots. All new dependencies are development-only.

- [#14](https://github.com/scottlinddk/fintech-design-system/pull/14) [`1ab7287`](https://github.com/scottlinddk/fintech-design-system/commit/1ab7287f0745795beb56e8c3643963a9e52f55bb) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Split component styles into individual styles/components/*.css files, preserving the public stylesheet imports and the exact declaration order and values. No visual or cascade change is intended.

## 0.2.0

### Minor Changes

- [#4](https://github.com/scottlinddk/fintech-design-system/pull/4) [`17feaaf`](https://github.com/scottlinddk/fintech-design-system/commit/17feaaf495ee16c1b90783e5fa1dde291493ae24) Thanks [@scottlinddk](https://github.com/scottlinddk)! - Add shared primitives extracted from Funder and Investor: `Panel`, `Metric`, `KeyValue`, `Badge`, `Notice`, `EmptyState`, `Field`, `Input`, `Select`, `Textarea`, `Meter`, `SegmentedMeter`, `DistributionList` and `Menu`. Add `--fds-radius-lg` and `--fds-radius-sm` tokens, and light-theme overrides (`success`, `warn`, `danger`, `muted-strong`, `line-soft`, `panel-soft`) in the Portare theme so tones keep WCAG contrast.

## 0.1.0 (unreleased)

- Lock npm dependencies, use reproducible CI and publish installs, and align package exports with build output.

- Initial Funder-derived tokens, three brand themes, accessible Button primitive and Vite+ npm publishing setup.
