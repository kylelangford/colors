# Color System README — LLM Code-Generation Profile

## 1. Objective

This file describes how a code-generation agent should use the project color system.

Goal: generate UI code that uses **design tokens** (CSS variables) instead of raw hex colors.  
All color usage must go through the tokens defined in the core color file (e.g. `colors.css` or `colors.scss`).

---

## 2. Token Layers (Hierarchy)

There are three conceptual layers of tokens:

1. **Base Palette (DO NOT use directly in components)**  
   - Raw colors and brand names (e.g. `--scrap-green`, `--twilight`, `--future-yellow`, `--neutral-100`).  
   - Purpose: implementation details for the design system.  
   - These are only for defining higher-level tokens.

2. **Semantic Tokens (Preferred for most styling)**  
   - Express **UI roles**, not specific colors.  
   - Examples:  
     - Layout: `--color-bg-body`, `--color-bg-surface`, `--color-border-default`  
     - Text: `--color-text`, `--color-text-muted`, `--color-text-inverse`  
     - Brand: `--color-primary`, `--color-primary-strong`, `--color-on-primary`  
     - Feedback: `--color-success-*`, `--color-error-*`, `--color-warning-*`, `--color-info-*`  
     - Shell: `--color-shell-bg`, `--color-shell-text`, etc.  
   - These should be the **default choice** when implementing new components.

3. **Component Tokens (Use within specific component implementations)**  
   - Specializations of semantic tokens for a particular component family.  
   - Examples:  
     - Buttons: `--btn-primary-bg`, `--btn-secondary-text`, `--btn-danger-bg-hover`  
     - Forms: `--input-bg`, `--input-border-error`, `--input-placeholder`  
     - Alerts: `--alert-success-bg`, `--alert-error-text`, etc.  
     - Badges: `--badge-info-bg`, `--badge-neutral-text`, etc.  
   - Prefer these when they exist for the component being implemented.

---

## 3. Rules for Color Usage

When generating or modifying UI code, follow these rules in order:

1. **Use component tokens when available.**  
   - Example: For a primary button background, use `var(--btn-primary-bg)` — not `var(--color-primary)` and never a hex value.

2. **If no component token fits, use the closest semantic token.**  
   - Example: For a generic card background, use `var(--color-bg-surface)`.

3. **Do NOT use base palette tokens directly in components.**  
   - Example: Avoid `var(--scrap-green)` inside button CSS or component styles.

4. **Never hardcode hex colors in components.**  
   - All color decisions must map to an existing token.

5. **Preserve accessibility intent.**  
   - Bright brand colors (`--scrap-green`, `--cyber-green`, `--future-yellow`) are primarily for **backgrounds and accents**, not for long text on white.  
   - Do not use `--future-yellow` as foreground text on light backgrounds.

---

## 4. Typical Mapping Patterns

When creating or updating components, map roles to tokens as follows.

### 4.1 Layout

- Page background: `var(--color-bg-body)`  
- Card / panel background: `var(--color-bg-surface)`  
- Subtle inset areas: `var(--color-bg-surface-alt)`  
- Dividers / borders: `var(--color-border-default)` or `var(--color-border-subtle)`  

### 4.2 Text

- Primary body text: `var(--color-text)`  
- Headings: `var(--color-text-strong)`  
- Muted metadata / timestamps: `var(--color-text-muted)`  
- Labels and subtle statuses: `var(--color-text-soft)`  
- Text on dark backgrounds / primary buttons: `var(--color-text-inverse)`  
- Links:  
  - Default: `var(--color-text-link)`  
  - Hover: `var(--color-text-link-hover)`  
  - Visited: `var(--color-text-link-visited)`  

### 4.3 Buttons

- **Primary button**  
  - Background: `var(--btn-primary-bg)`  
  - Text: `var(--btn-primary-text)`  
  - Border: `var(--btn-primary-border)`  
  - Hover background: `var(--btn-primary-bg-hover)`  

- **Secondary button**  
  - Background: `var(--btn-secondary-bg)`  
  - Text: `var(--btn-secondary-text)`  
  - Border: `var(--btn-secondary-border)`  
  - Hover background: `var(--btn-secondary-bg-hover)`  

- **Ghost / neutral button**  
  - Background: `var(--btn-ghost-bg)`  
  - Text: `var(--btn-ghost-text)`  
  - Border: `var(--btn-ghost-border)`  
  - Hover background: `var(--btn-ghost-bg-hover)`  

- **Destructive button**  
  - Background: `var(--btn-danger-bg)`  
  - Text: `var(--btn-danger-text)`  
  - Border: `var(--btn-danger-border)`  
  - Hover background: `var(--btn-danger-bg-hover)`  

### 4.4 Inputs and Forms

- Input background: `var(--input-bg)`  
- Border: `var(--input-border)`  
- Hover border: `var(--input-border-hover)`  
- Focus border: `var(--input-border-focus)`  
- Error border: `var(--input-border-error)`  
- Text: `var(--input-text)`  
- Placeholder: `var(--input-placeholder)`  
- Label: `var(--input-label)`  
- Helper text: `var(--input-helper-text)`  
- Error text: `var(--input-error-text)`  
- Disabled background: `var(--input-disabled-bg)`  
- Disabled text: `var(--input-disabled-text)`  

### 4.5 Alerts

- **Success**  
  - Background: `var(--alert-success-bg)`  
  - Border: `var(--alert-success-border)`  
  - Icon: `var(--alert-success-icon)`  
  - Text: `var(--alert-success-text)`  

- **Error**  
  - Background: `var(--alert-error-bg)`  
  - Border: `var(--alert-error-border)`  
  - Icon: `var(--alert-error-icon)`  
  - Text: `var(--alert-error-text)`  

- **Warning**  
  - Background: `var(--alert-warning-bg)`  
  - Border: `var(--alert-warning-border)`  
  - Icon: `var(--alert-warning-icon)`  
  - Text: `var(--alert-warning-text)`  

- **Info**  
  - Background: `var(--alert-info-bg)`  
  - Border: `var(--alert-info-border)`  
  - Icon: `var(--alert-info-icon)`  
  - Text: `var(--alert-info-text)`  

### 4.6 Badges / Chips

- Neutral badge:  
  - Background: `var(--badge-neutral-bg)`  
  - Text: `var(--badge-neutral-text)`  

- Info badge:  
  - Background: `var(--badge-info-bg)`  
  - Text: `var(--badge-info-text)`  

- Success badge:  
  - Background: `var(--badge-success-bg)`  
  - Text: `var(--badge-success-text)`  

- Error badge:  
  - Background: `var(--badge-error-bg)`  
  - Text: `var(--badge-error-text)`  

- Soft pink pill badge:  
  - Background: `var(--badge-pill-soft-pink-bg)`  
  - Text: `var(--badge-pill-soft-pink-text)`  

---

## 5. When Adding New Components

When generating new component styles:

1. **Check for an existing component token family.**  
   - If you are building a variant of a button, input, alert, or badge, use the existing tokens.

2. **If no component family exists, use semantic tokens.**  
   - Example: a “card” component can use:  
     - Background: `var(--color-bg-surface)`  
     - Text: `var(--color-text)`  
     - Border: `var(--color-border-subtle)`  

3. **Follow naming conventions if new tokens are absolutely required.**  
   - Pattern: `--[component]-[element]-[state]-[property]`  
   - Example: `--card-header-bg`, `--tag-soft-bg` (to be defined at design-system level, not ad hoc in a single file).

4. **Do not invent arbitrary hex values.**  
   - Map all colors to existing tokens, or request new tokens at the design-system layer.

---

## 6. Special Notes on Brand Colors

- `--scrap-green`: primary brand color. Use via `--color-primary` or relevant component tokens, not directly.  
- `--twilight`: strong accent and dark counterpart; used for emphasis and info states.  
- `--future-yellow`: warning background. Do **not** use as text color on white or light backgrounds.  
- `--red-eye`: canonical error / danger color.

---

## 7. Minimal Example for Agents

When asked to style a new card component, a valid output should look like this:

```css
.card {
  background-color: var(--color-bg-surface);
  border: 1px solid var(--color-border-subtle);
  color: var(--color-text);
  padding: 1.5rem;
  border-radius: 0.75rem;
}

.card__title {
  color: var(--color-text-strong);
  margin-bottom: 0.5rem;
}

.card__meta {
  color: var(--color-text-muted);
  font-size: 0.875rem;
}

.card__link {
  color: var(--color-text-link);
  text-decoration: none;
}

.card__link:hover {
  color: var(--color-text-link-hover);
}
```

This code respects the token hierarchy, uses no raw hex values, and only references design tokens.
