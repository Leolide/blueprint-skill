---
name: blueprint-usage
description: >
  Blueprint.js 6.x usage guide for building UIs with @blueprintjs/core, its
  token system, and OSDK React components. Use when the user works with
  Blueprint.js (the `bp6-` class prefix), asks to "use Blueprint", "add a
  Button/Dialog/FormGroup", "theme with --bp-* tokens", set up Blueprint CSS
  layers, map a Figma design to Blueprint components, or style custom elements
  with the Blueprint palette/surface/typography tokens.
  Covers components, `--bp-*` tokens, CSS `@layer` setup, intent-based color,
  spacing/z-index rules, accessibility, and anti-patterns.
  Do NOT use for non-Blueprint libraries (Base UI, MUI, Ant, Chakra) or for
  OSDK data-layer questions (client/provider/hooks).
---

# Blueprint.js — Usage Guide

This skill covers Blueprint.js 6.x components, tokens, CSS layers, and patterns
for building Foundry/OSDK frontends. It pairs with an OSDK data + layout guide:
where this guide says "the OSDK guide," it means whatever guide covers OSDK
project setup, `--osdk-*` tokens, and layout patterns in your project.

---

## Additional Rules (Blueprint.js)

1. **Use Blueprint.js 6.x components** — build with `@blueprintjs/core` (v6+) and related packages
2. **Use Blueprint token system for styling** — `intent` props for color (`Intent.PRIMARY`, `Intent.DANGER`, etc.), `--bp-palette-*` tokens in custom CSS (no hard-coded hex or oklch values)

> **Color note:** CSS token overrides in the `custom.theme` layer currently only affect OSDK components. Blueprint.js components render their own colors regardless of palette token changes.

---

## Blueprint.js Packages

```bash
# Blueprint.js 6.x (required — OSDK components depend on Blueprint 6)
npm install @blueprintjs/core @blueprintjs/icons @blueprintjs/select
```

> **Blueprint version:** OSDK requires **Blueprint 6.x**, which uses the `bp6-` CSS class prefix. Do not install Blueprint 5.x — the `--bp-palette-*` tokens are defined in Blueprint 6's CSS. If you see `var(--bp-palette-*)` values resolving to nothing, check your Blueprint version.

## CSS Setup (Blueprint)

In your main CSS entry point (e.g., `src/index.css`):

```css
@layer osdk.styles;

@import "@osdk/react-components/styles.css" layer(osdk.styles);
@import "@blueprintjs/icons/lib/css/blueprint-icons.css";
```

Or if you prefer JS imports (in `src/main.tsx`):

```ts
import "@osdk/react-components/styles.css";
import "@blueprintjs/icons/lib/css/blueprint-icons.css";
```

> **Note:** `@osdk/react-components/styles.css` already imports Blueprint 6's CSS internally. You do **not** need to separately import `@blueprintjs/core/lib/css/blueprint.css` — doing so creates duplication. You only need the icons import because it is a separate CSS bundle.

---

## Component Selection Priority (Blueprint.js)

1. **Blueprint.js components first:** Use `@blueprintjs/core` and related packages for all interactive elements (pre-styled, accessible, well-tested)
2. **Blueprint token system:** Use `--bp-palette-*` and `intent` props for all color and styling decisions
3. **OSDK components for data-bound UI:** Use `@osdk/react-components/experimental` (e.g. `ObjectTable`) when rendering OSDK-backed data. Fall back to `@blueprintjs/table` only for non-OSDK data that ObjectTable cannot handle.
4. **Figma designs as visual reference** — when provided, extract layout, spacing, and color specs; map everything to Blueprint.js components and tokens
5. **Existing project components:** Search the codebase if unsure
6. **Fallback: Use semantic HTML** — only when no Blueprint.js or OSDK equivalent exists
7. **Never: Build interactive components from scratch** — Blueprint.js provides accessibility, keyboard navigation, ARIA automatically

---

## Blueprint.js Components Available

See https://blueprintjs.com/docs for the full reference.

**Interactive Controls:**

- `Button`, `AnchorButton` — primary and icon-only buttons
- `Checkbox`, `Radio`, `RadioGroup`, `Switch` — form controls
- `Slider`, `RangeSlider`, `MultiSlider` — range inputs
- `InputGroup`, `TextArea`, `NumericInput`, `EditableText` — text inputs
- `HTMLSelect`, `Select` (`@blueprintjs/select`) — dropdowns
- `Suggest`, `MultiSelect` (`@blueprintjs/select`) — combo/autocomplete

**Overlays & Popups:**

- `Dialog`, `Alert` — modal dialogs
- `Popover`, `Tooltip` — floating content
- `Menu`, `MenuItem`, `MenuDivider`, `ContextMenu` — menus
- `Drawer` — side panel overlays

**Layout & Structure:**

- `Tabs`, `Tab` — tabbed navigation
- `Collapse` — collapsible sections / accordion
- `Card`, `CardList` — content containers
- `Divider`, `Section` — structural elements
- `FormGroup`, `ControlGroup` — form layouts
- `Navbar`, `NavbarGroup`, `NavbarHeading` — top navigation
- `Breadcrumbs` — breadcrumb navigation

**Feedback & Display:**

- `Spinner`, `ProgressBar` — loading states
- `Toast`, `Toaster` — notifications
- `Tag`, `CompoundTag` — labels and badges
- `Callout` — inline alert/info blocks
- `NonIdealState` — empty/error states
- `Icon` — iconography

---

## Figma Pattern → Blueprint.js Component Mapping

When you see these patterns in Figma, use these Blueprint.js components:

| Figma Pattern             | Component to Use                                  | Import                                      |
| ------------------------- | ------------------------------------------------- | ------------------------------------------- |
| Action buttons            | `Button`                                          | `@blueprintjs/core`                         |
| Icon-only buttons         | `Button` with `icon` prop                         | `@blueprintjs/core`                         |
| Checkbox inputs           | `Checkbox`                                        | `@blueprintjs/core`                         |
| Radio buttons             | `Radio` / `RadioGroup`                            | `@blueprintjs/core`                         |
| Toggle switches           | `Switch`                                          | `@blueprintjs/core`                         |
| Text inputs               | `InputGroup`                                      | `@blueprintjs/core`                         |
| Numeric inputs            | `NumericInput`                                    | `@blueprintjs/core`                         |
| Textarea                  | `TextArea`                                        | `@blueprintjs/core`                         |
| Dropdown/Select           | `HTMLSelect` or `Select`                          | `@blueprintjs/core` / `@blueprintjs/select` |
| Combobox/Autocomplete     | `Suggest`                                         | `@blueprintjs/select`                       |
| Multi-select              | `MultiSelect`                                     | `@blueprintjs/select`                       |
| Modal dialogs             | `Dialog`                                          | `@blueprintjs/core`                         |
| Confirmation dialogs      | `Alert`                                           | `@blueprintjs/core`                         |
| Popover/Tooltip           | `Popover` / `Tooltip`                             | `@blueprintjs/core`                         |
| Collapsible sections      | `Collapse`                                        | `@blueprintjs/core`                         |
| Tabs                      | `Tabs` / `Tab`                                    | `@blueprintjs/core`                         |
| Filter sidebar            | `Checkbox` + `Collapse` + layout                  | `@blueprintjs/core`                         |
| Form fields               | `FormGroup` wrapping `InputGroup`                 | `@blueprintjs/core`                         |
| Progress bar              | `ProgressBar`                                     | `@blueprintjs/core`                         |
| Toast notifications       | `Toaster` / `Toast`                               | `@blueprintjs/core`                         |
| Data table (OSDK objects) | `@osdk/react-components` ObjectTable | Style with `--osdk-table-*` tokens. Read API from `node_modules/@osdk/react-components/`. |
| Empty / error states      | `NonIdealState`                                   | `@blueprintjs/core`                         |
| Info / alert callout      | `Callout`                                         | `@blueprintjs/core`                         |
| Tags / badges             | `Tag`                                             | `@blueprintjs/core`                         |

---

## Visual System Rules

### Color System

There are **three distinct contexts** for color. Use the right approach for each:

| Context | Color approach |
|---------|---------------|
| Blueprint.js components | Use `intent` prop only — **do not override Blueprint's colors** |
| Custom / non-Blueprint components | Use `--bp-palette-*` CSS tokens |
| OSDK components | Use `--osdk-*` tokens (which reference `--bp-palette-*` internally) |

> **Note:** Blueprint.js renders its own colors regardless of what palette tokens you set. This is expected — the component structure and `--bp-palette-*` token usage in custom CSS makes future theming or brand alignment straightforward.

#### 1. Blueprint.js Components — Use Intent Props, Do Not Override Colors

For any Blueprint.js component, use the `intent` prop to convey color semantics. **Do not write CSS that overrides Blueprint's color styling.**

```tsx
import { Intent } from '@blueprintjs/core';

// ✅ DO: set intent and let Blueprint render its own colors
<Button intent={Intent.PRIMARY}>Save</Button>
<Button intent={Intent.SUCCESS}>Confirm</Button>
<Button intent={Intent.DANGER}>Delete</Button>
<Button intent={Intent.WARNING}>Caution</Button>
<Callout intent={Intent.PRIMARY} title="Info">...</Callout>
<Tag intent={Intent.SUCCESS}>Active</Tag>

// ❌ DO NOT: override Blueprint's colors in CSS
// .bp6-button { background-color: #005EB8 !important; }  ← never do this
```

#### 2. Custom / Non-Blueprint Components — Use `--bp-palette-*` Tokens

For any component or element you build yourself (layout wrappers, custom cards, metric values, labels, etc.), use `--bp-palette-*` CSS tokens for all color values. Never hard-code hex or oklch values.

**Token source chain:**

- **`@osdk/react-components/styles.css`** is the single import you need. It internally imports **Blueprint 6's CSS**, which defines all `--bp-*` tokens (`--bp-palette-*`, `--bp-surface-*`, `--bp-typography-*`, `--bp-intent-*`, etc.). It then layers on OSDK Level 2 tokens (`--osdk-*`) that reference the Blueprint tokens.
- **Blueprint 6 is required.** The `--bp-palette-*` tokens are defined in Blueprint 6's CSS. If you have Blueprint 5 installed instead, all `var(--bp-palette-*)` references resolve to nothing with no error — your custom CSS will silently have no colors.
- **Reference file:** `tokens/theme-override.css` lists default values for palette (`--bp-palette-*`), surface (`--bp-surface-*`), and OSDK (`--osdk-*`) tokens only.
- **This guide:** Typography, emphasis, iconography, and intent token tables below document the remaining tokens (these come from the runtime import, not the reference file).

**Token naming convention:** `--bp-palette-{color}-{1-5}` where 1 = darkest, 5 = lightest.

**Available color scales:** black, white, dark-gray, gray, light-gray, blue, green, orange, red, cerulean, forest, gold, indigo, lime, rose, sepia, turquoise, vermilion, violet.

**Usage in CSS for custom components:**

```css
.metric-card {
    background-color: var(--bp-palette-white);
    border: var(--bp-surface-border-width) solid var(--bp-surface-border-color-default);
    color: var(--bp-palette-dark-gray-1);
}

.metric-value { color: var(--bp-palette-blue-3); }
.metric-value:hover { color: var(--bp-palette-blue-4); }
.status-success { color: var(--bp-palette-green-3); }
.status-error { color: var(--bp-palette-red-3); }
```

**Common `--bp-palette-*` mappings:**

| Visual use | Token | Scale note |
|-----------|-------|------------|
| Primary text | `var(--bp-palette-dark-gray-1)` | Darkest gray |
| Secondary/muted text | `var(--bp-palette-gray-1)` | Mid gray |
| Card / panel background | `var(--bp-palette-white)` | |
| Page background | `var(--bp-palette-light-gray-5)` | Lightest gray |
| Borders / dividers | `var(--bp-palette-light-gray-1)` | |
| Strong borders | `var(--bp-palette-gray-3)` | |
| Primary action | `var(--bp-palette-blue-3)` | Mid blue |
| Primary hover | `var(--bp-palette-blue-4)` | Lighter blue |
| Success / positive | `var(--bp-palette-green-3)` | |
| Error / destructive | `var(--bp-palette-red-3)` | |
| Warning / caution | `var(--bp-palette-orange-3)` | |
| Selected row bg | `var(--bp-palette-blue-5)` | Very light blue |

**Surface tokens** — use `--bp-surface-*` tokens for borders, shadows, spacing, z-index, and intent-based backgrounds in custom components:

| Use | Token |
|-----|-------|
| Default border | `var(--bp-surface-border-color-default)` |
| Strong border | `var(--bp-surface-border-color-strong)` |
| Border width | `var(--bp-surface-border-width)` |
| Border radius | `var(--bp-surface-border-radius)` |
| Subtle shadow | `var(--bp-surface-shadow-0)` |
| Low elevation | `var(--bp-surface-shadow-1)` |
| Mid elevation | `var(--bp-surface-shadow-2)` |
| High elevation | `var(--bp-surface-shadow-3)` |
| Overlay elevation | `var(--bp-surface-shadow-4)` |
| Base spacing unit | `var(--bp-surface-spacing)` (4px) |
| Z-index layers | `var(--bp-surface-z-index-{0-4})` (0, 10, 20, 30, 40) |
| Code background | `var(--bp-surface-color-code)` |
| Intent layer overlay | `var(--bp-surface-layer-{default,primary,success,warning,danger})` |
| Intent background (rest) | `var(--bp-surface-background-color-{intent}-rest)` |
| Intent background (hover) | `var(--bp-surface-background-color-{intent}-hover)` |
| Intent background (active) | `var(--bp-surface-background-color-{intent}-active)` |
| Intent background (disabled) | `var(--bp-surface-background-color-{intent}-disabled)` |

**Intent tokens** — the foundation for all semantic colors:

| Use | Token |
|-----|-------|
| Intent color (rest state) | `var(--bp-intent-{default,primary,success,warning,danger}-rest)` |
| Intent color (hover) | `var(--bp-intent-{default,primary,success,warning,danger}-hover)` |
| Intent color (active) | `var(--bp-intent-{default,primary,success,warning,danger}-active)` |
| Intent color (disabled) | `var(--bp-intent-{default,primary,success,warning,danger}-disabled)` |
| Intent foreground | `var(--bp-intent-{default,primary,success,warning,danger}-foreground)` |

> **When to use intent tokens directly:** Prefer `--bp-palette-*` for straightforward color needs. Use `--bp-intent-*` tokens when you need to match Blueprint's interactive state behavior (rest/hover/active/disabled) in custom components that aren't using Blueprint's built-in `intent` prop.

**Typography tokens:**

| Use | Token |
|-----|-------|
| Default font family | `var(--bp-typography-family-default)` |
| Monospace font family | `var(--bp-typography-family-mono)` |
| Body text (x-small) | `var(--bp-typography-size-body-x-small)` (10px) |
| Body text (small) | `var(--bp-typography-size-body-small)` (12px) |
| Body text (medium) | `var(--bp-typography-size-body-medium)` (14px) |
| Body text (large) | `var(--bp-typography-size-body-large)` (16px) |
| Heading (small) | `var(--bp-typography-size-heading-small)` (16px) |
| Heading (medium) | `var(--bp-typography-size-heading-medium)` (20px) |
| Heading (large) | `var(--bp-typography-size-heading-large)` (24px) |
| Heading (x-large) | `var(--bp-typography-size-heading-x-large)` (28px) |
| Heading (display) | `var(--bp-typography-size-heading-display)` (46px) |
| Code text (small/medium/large) | `var(--bp-typography-size-code-{small,medium,large})` |
| Normal weight | `var(--bp-typography-weight-default)` (400) |
| Bold weight | `var(--bp-typography-weight-bold)` (600) |
| Default line height | `var(--bp-typography-line-height-default)` (1.28581) |
| Large line height | `var(--bp-typography-line-height-large)` (1.5) |
| Muted text color | `var(--bp-typography-color-muted)` |
| Text color by intent/state | `var(--bp-typography-color-{intent}-{state})` |

**Emphasis tokens:**

| Use | Token |
|-----|-------|
| Transition duration | `var(--bp-emphasis-transition-duration)` (100ms) |
| Default ease | `var(--bp-emphasis-ease-default)` |
| Bounce ease | `var(--bp-emphasis-ease-bounce)` |
| Focus ring color | `var(--bp-emphasis-focus-color)` |
| Focus ring width | `var(--bp-emphasis-focus-width)` (2px) |
| Focus ring offset | `var(--bp-emphasis-focus-offset)` (2px) |
| Reduced motion flag | `var(--bp-emphasis-motion-reduced)` (0) |

**Iconography tokens:**

| Use | Token |
|-----|-------|
| Small icon size | `var(--bp-iconography-size-small)` (16px) |
| Default icon size | `var(--bp-iconography-size-default)` (20px) |
| Muted icon color | `var(--bp-iconography-color-muted)` |
| Icon color by intent/state | `var(--bp-iconography-color-{intent}-{state})` |

#### Color Usage Rules

1. **Blueprint.js components** — use `intent` prop only; never override Blueprint's color CSS
2. **Custom/non-Blueprint components** — use `--bp-palette-*` tokens; never hard-code hex or oklch values
3. **OSDK components** — use `--osdk-*` tokens
4. **Never hard-code colors** — no hex codes, no raw oklch values in component code

---

## CSS Layers & Theme Overrides

### Basic setup (no theme overrides)

For most projects, the simple import from the CSS Setup section is sufficient:

```css
@layer osdk.styles;

@import "@osdk/react-components/styles.css" layer(osdk.styles);
@import "@blueprintjs/icons/lib/css/blueprint-icons.css";
```

> **Important:** `@osdk/react-components/styles.css` already imports Blueprint 6's CSS internally. Do **not** also import `@blueprintjs/core/lib/css/blueprint.css` — this creates duplication and can cause specificity conflicts.

### Advanced setup (with theme overrides)

If you need to override token values (e.g., rebrand the primary color), use CSS `@layer` to control specificity:

```css
/**
 * CSS Layer setup — add a custom.theme layer for overrides
 */
@layer osdk.styles, custom.theme;

/* Import OSDK styles (includes Blueprint 6 CSS + OSDK tokens + component styles) */
@import "@osdk/react-components/styles.css" layer(osdk.styles);

/* Import your theme overrides */
@import "./theme-overrides.css" layer(custom.theme);

/* Blueprint icons (separate bundle, not included in styles.css) */
@import "@blueprintjs/icons/lib/css/blueprint-icons.css";

#root {
  isolation: isolate;
}
```

**Layer order (lowest → highest specificity):**

1. `osdk.styles` — Blueprint Level 1 tokens (`--bp-*`) + OSDK Level 2 tokens (`--osdk-*`) + component styles
2. `custom.theme` — Your project's theme overrides (highest priority)

**Theme override example** — to change the primary intent to green, create a `theme-overrides.css`:

```css
/* theme-overrides.css */
:root {
    --bp-intent-primary-rest: var(--bp-palette-green-3);
    --bp-intent-primary-hover: var(--bp-palette-green-2);
    --bp-intent-primary-active: var(--bp-palette-green-1);
    --bp-intent-primary-disabled: var(--bp-palette-green-4);
}
```

Because `custom.theme` is the highest layer, your overrides will apply to all Blueprint and OSDK components that use `--bp-intent-primary-*` tokens.

**Why `isolation: isolate` on `#root`?** This creates a new stacking context so that z-index values inside your app don't leak out and conflict with external overlays (portals, modals rendered outside `#root`).

---

## Blueprint.js Component Usage Pattern

**Always follow this approach:**

```tsx
import { Button, FormGroup, InputGroup, Intent } from '@blueprintjs/core';

// Blueprint components: use intent, do not style colors
function PrimaryButton({ children, onClick }) {
    return (
        <Button intent={Intent.PRIMARY} onClick={onClick}>
            {children}
        </Button>
    );
}

// Form fields with FormGroup wrapper
function SearchField({ value, onChange }) {
    return (
        <FormGroup label="Search" labelFor="search-input">
            <InputGroup
                id="search-input"
                value={value}
                onChange={onChange}
                leftIcon="search"
                placeholder="Search..."
            />
        </FormGroup>
    );
}
```

**Custom wrapper/layout elements alongside Blueprint:**

```tsx
// Custom layout uses --bp-palette-* tokens; Blueprint components inside keep their own colors
function MetricCard({ label, value }) {
    return (
        <div className="metric-card">   {/* custom element → use --bp-palette-* */}
            <span className="metric-value">{value}</span>
            <span className="metric-label">{label}</span>
        </div>
    );
}
```

```css
/* Custom elements use --bp-* tokens for colors, borders, and typography */
.metric-card {
    background-color: var(--bp-palette-white);
    border: var(--bp-surface-border-width) solid var(--bp-surface-border-color-default);
}

.metric-value {
    color: var(--bp-palette-dark-gray-1);
    font-size: var(--bp-typography-size-heading-large);
}

.metric-label {
    color: var(--bp-palette-gray-1);
    font-size: var(--bp-typography-size-body-small);
}
```

**Why this approach:**

- Blueprint.js handles accessibility (ARIA, keyboard navigation, focus management)
- Not overriding Blueprint colors avoids fighting the library and keeps upgrades smooth
- `--bp-palette-*` tokens in custom CSS create a single swap point for brand theming
- OSDK tokens already reference `--bp-palette-*`, so they update automatically

---

## Component Implementation Process

**Decision tree (for each UI element):**

```
1. Is this a data table?
   ├─ Yes → Can ObjectTable (@osdk/react-components/experimental) handle it?
   │    ├─ Yes → Use ObjectTable
   │    └─ No (non-OSDK data) → Use @blueprintjs/table
   └─ No ↓
2. Is there a Blueprint.js component for this pattern?
   ├─ Yes → Use Blueprint.js, apply spacing/typography, use intent for color
   └─ No → Can you build with semantic HTML?
       ├─ Yes → Use semantic HTML (e.g., <form>, <details>)
       └─ No → Ask user for guidance
```

**With Figma — implementation steps:**

1. **Identify pattern** — what is this UI element? (button, dialog, table, etc.)
2. **Find Blueprint.js component** — check list above or https://blueprintjs.com/docs
3. **Extract Figma specs** — map colors to Blueprint intents, measure spacing, verify typography
4. **Implement** — import Blueprint component, set intent prop, apply spacing overrides if needed
5. **Verify** — compare with Figma design; spacing/typography should match exactly, colors will approximate

**Without Figma — implementation steps:**

1. **Identify pattern** — what is the user asking for? (button, dialog, table, etc.)
2. **Find Blueprint.js component** — check list above or https://blueprintjs.com/docs
3. **Check existing codebase** — look for similar components and match their spacing/typography
4. **Implement** — import Blueprint component, use intent props, follow layout patterns
5. **Verify** — confirm visual consistency with existing components in the project

---

## Typography System

Use `--bp-typography-*` tokens for font sizing and weights:

```css
.metric-large { font-size: var(--bp-typography-size-heading-large); font-weight: var(--bp-typography-weight-default); }
.label        { font-size: var(--bp-typography-size-body-small);    font-weight: var(--bp-typography-weight-bold); }
.body         { font-size: var(--bp-typography-size-body-medium);   font-weight: var(--bp-typography-weight-default); }
.heading      { font-size: var(--bp-typography-size-heading-medium); font-weight: var(--bp-typography-weight-bold); }
```

Reference scale:

| Role | Token | Value |
|------|-------|-------|
| Big numbers | `--bp-typography-size-heading-large` | 24px |
| Labels | `--bp-typography-size-body-small` | 12px |
| Body / table text | `--bp-typography-size-body-medium` | 14px |
| Section headings | `--bp-typography-size-heading-medium` | 20px |
| Normal weight | `--bp-typography-weight-default` | 400 |
| Bold weight | `--bp-typography-weight-bold` | 600 |
| Default line height | `--bp-typography-line-height-default` | 1.28581 |
| Large line height | `--bp-typography-line-height-large` | 1.5 |

---

## Spacing

> **Spacing rule:** All padding, margin, and gap values must be multiples of `var(--bp-surface-spacing)` (4px). Use `calc(var(--bp-surface-spacing) * N)` — for example, 8px → `* 2`, 12px → `* 3`, 16px → `* 4`. Never use arbitrary pixel values for spacing.

**Z-index:** Use `var(--bp-surface-z-index-{0-4})` tokens (0, 10, 20, 30, 40) instead of arbitrary values like `z-index: 9999`.

---

## When to Use Each Blueprint.js Component

**Button:**

- Primary actions: `intent="primary"`
- Minimal/ghost buttons: `minimal` prop
- Icon-only: `icon="icon-name"` with no children, add `aria-label`
- Sizes: `small` for tables/compact UI, default for main actions

**Checkbox:**

- Filters: inline without FormGroup for compact mode
- Selection: First column in tables
- Use `indeterminate` prop for partial selection state

**Collapse:**

- Filter sections: `isOpen` state controlled by toggle button
- `keepChildrenMounted` to preserve filter state when collapsed

**FormGroup:**

- Always wrap form inputs with FormGroup for label association
- Use `helperText` for hints, `intent` + `helperText` for validation messages

**NonIdealState:**

- Empty tables: show with descriptive title and action button
- Error states: use `icon="error"` with error message and retry action

---

## State Handling Patterns (Blueprint)

**Loading states:**

- DO NOT hide existing data while reloading
- Use `Spinner` or `ProgressBar` alongside current data
- Disable interactions during load (`disabled` prop on Blueprint components)

**Empty states:**

- Use `NonIdealState` with a clear description
- Keep filters visible
- Suggest actions to populate data

**Error states:**

- Use `Callout` with `intent={Intent.DANGER}` for error messages
- Preserve form data
- Actionable error recovery

---

## Blueprint-Specific Accessibility

| Guideline | Implementation |
|-----------|---------------|
| `aria-label` on icon-only buttons | `<Button icon="filter" aria-label="Open filters" />` |
| Color contrast | Use `--bp-palette-dark-gray-1` on `--bp-palette-white` (passes WCAG AA) |
| `aria-live` for OSDK loading | Wrap loading/error states: `<div aria-live="polite"><Spinner aria-label="Loading" /></div>` |
| Focus rings | Blueprint handles `:focus-visible` automatically; use `--bp-emphasis-focus-*` tokens for custom elements |

---

## Blueprint-Specific Form Patterns

**Loading button:**

```tsx
const [isSaving, setIsSaving] = useState(false);

<Button
    intent={Intent.PRIMARY}
    loading={isSaving}
    onClick={async () => {
        setIsSaving(true);
        try { await saveData(); }
        finally { setIsSaving(false); }
    }}
>
    Save
</Button>
```

**Confirm destructive actions:**

```tsx
const [isDeleteOpen, setIsDeleteOpen] = useState(false);

<Alert
    isOpen={isDeleteOpen}
    intent={Intent.DANGER}
    icon="trash"
    confirmButtonText="Delete"
    cancelButtonText="Cancel"
    onConfirm={handleDelete}
    onCancel={() => setIsDeleteOpen(false)}
>
    Are you sure you want to delete this item? This action cannot be undone.
</Alert>
```

**Inline validation:**

```tsx
<FormGroup
    label="Email"
    intent={emailError ? Intent.DANGER : undefined}
    helperText={emailError || "Enter your email address"}
>
    <InputGroup
        type="email"
        value={email}
        onChange={e => setEmail(e.target.value)}
        intent={emailError ? Intent.DANGER : undefined}
    />
</FormGroup>
```

---

## Blueprint-Specific Implementation Checklist

In addition to your project's shared OSDK/frontend checklist (see the OSDK guide):

- [ ] Used `intent` prop for color semantics (not hex values)
- [ ] Used `--bp-palette-*` and `--bp-surface-*` tokens in custom CSS (no hex codes)
- [ ] Typography uses `--bp-typography-*` tokens (not hard-coded px values)
- [ ] CSS `@layer` setup in place (osdk.styles, custom.theme) if overriding tokens
- [ ] No other pre-styled component libraries added alongside Blueprint
- [ ] Blueprint icons imported: `@blueprintjs/icons/lib/css/blueprint-icons.css`
- [ ] No emoji used as icons (use Blueprint `Icon` component)

---

## Blueprint-Specific Anti-Patterns

**DO NOT:**

- Override Blueprint's colors in CSS (`.bp6-button { background-color: ... }`)
- Use `intent` to hard-code hex overrides — use the intent system as intended
- Add other pre-styled component libraries (Material-UI, Ant Design, Chakra, etc.)
- Use semantic HTML `<table>` for data tables (use `@blueprintjs/table` or ObjectTable)
- Hard-code color hex values (use `--bp-palette-*` tokens)
- Use scale transforms on hover (causes layout shift)

**DO:**

- Use `intent` prop on Blueprint components for color semantics
- Use `--bp-palette-*` CSS tokens in custom CSS
- Import Blueprint components like: `import { Button, Intent } from '@blueprintjs/core'`
- Use `Spinner` for loading, `NonIdealState` for empty/error, `Callout` for alerts
- Use `FormGroup` to wrap all form inputs
- Use `--bp-surface-spacing` multiples for all spacing values

---

## Example Implementation Flow (Blueprint)

### With Figma designs

1. **Take screenshot** using Figma MCP tool
2. **Identify pattern** — match to the layout patterns in the OSDK guide
3. **Map to Blueprint.js** — for each element, find corresponding Blueprint.js component
4. **Extract specs** — map color intent (primary/success/danger/warning), measure spacing, verify typography
5. **Build hierarchy** — outer layout → sections → components → elements
6. **Implement components** — import from `@blueprintjs/core`, set intent props
7. **Add interactions** — buttons, filters, sorting, etc.
8. **Handle states** — loading (Spinner), error (Callout/NonIdealState), empty (NonIdealState)
9. **Verify visuals** — compare to design; spacing/typography should match exactly, colors will approximate

### Without Figma designs

1. **Clarify requirements** — ask the user what the component should do and what data it displays
2. **Identify pattern** — match to the layout patterns in the OSDK guide
3. **Check existing components** — search the codebase for similar UI and match their patterns
4. **Map to Blueprint.js** — select components from the mapping table
5. **Build hierarchy** — outer layout → sections → components → elements
6. **Implement components** — import from `@blueprintjs/core`, set intent props, use `--bp-palette-*` tokens
7. **Add interactions** — buttons, filters, sorting, etc.
8. **Handle states** — loading (Spinner), error (Callout/NonIdealState), empty (NonIdealState)
9. **Verify consistency** — compare to existing components in the project for visual alignment

### Example: Button Implementation

```tsx
import { Button, Intent } from "@blueprintjs/core";

function PrimaryButton({ children, onClick }) {
    return (
        <Button intent={Intent.PRIMARY} onClick={onClick}>
            {children}
        </Button>
    );
}
```

### Example: Filter Section with Collapse

```tsx
import { Button, Checkbox, Collapse } from "@blueprintjs/core";
import { useState } from "react";

function FilterSection({ title, options, selected, onChange }) {
    const [isOpen, setIsOpen] = useState(true);

    return (
        <div>
            <Button
                minimal
                fill
                alignText="left"
                rightIcon={isOpen ? "chevron-up" : "chevron-down"}
                onClick={() => setIsOpen(o => !o)}
            >
                {title}
            </Button>
            <Collapse isOpen={isOpen} keepChildrenMounted>
                {options.map(opt => (
                    <Checkbox
                        key={opt.value}
                        label={opt.label}
                        checked={selected.includes(opt.value)}
                        onChange={() => onChange(opt.value)}
                    />
                ))}
            </Collapse>
        </div>
    );
}
```
