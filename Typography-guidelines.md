# Typography

This folder contains the shared typography primitives for the product.

Using these primitives is mandatory to stay aligned with the Global Design System:

https://www.figma.com/design/AaT6MvmrhxgPLQjWt1qGDj/%F0%9F%96%A5%EF%B8%8F-DS-WEB-GLOBAL?node-id=8424-289495&p=f&m=dev

## Why this is required

- Keeps text styles consistent across pages and vendors.
- Centralizes token changes (font size, weight, line height, responsive behavior).
- Prevents style drift from ad-hoc `font-size` / `font-weight` declarations.

## What is in this folder

- `index.tsx`: `Typography` primitive with variant mapping and styled-system props.
- `i18nTypography.tsx`: `I18nTypography` wrapper that combines `Typography` with `<Translate />`.
- `typography.config.ts`: source of typography variants (desktop and responsive rules).

## Available variants

Use the DS variants only:

- `displayD1`
- `displayD2`
- `displayH1`
- `displayH2`
- `displayH3`
- `bodyLead`
- `bodyLeadBold`
- `body`
- `bodyCaption`
- `bodyCaptionBold`
- `bodyMicroCaption`

## Usage patterns

### 1) Local/non-translated text

```tsx
import { Typography } from 'components/typography';

<Typography variant="displayH2" margin="0 0 8px">
  Section title
</Typography>
```

### 2) Translated text (preferred when string is i18n)

```tsx
import { I18nTypography } from 'components/typography/i18nTypography';

<I18nTypography
  variant="body"
  id="lbl.accountSuspendedModalTip"
  margin="0"
/>
```

### 3) Semantic element override

```tsx
<I18nTypography as="p" variant="displayH3" id="lbl.someDescription" />
```

## Rules

- Prefer `I18nTypography` for translated copy.
- Prefer `Typography` for non-translated/static copy.
- Always pick one of the predefined DS `variant` values.
- Do not hardcode typography CSS in feature components when the primitive can be used.
- Keep spacing and layout concerns in layout primitives (`Box`, `Flex`) and use typography components for text semantics/scale.

## Do not

- Do not introduce new arbitrary font sizes/weights in feature components.
- Do not replace `Typography` with raw tags plus inline typography styles.
- Do not duplicate DS variant definitions outside `typography.config.ts`.

## References in codebase

- `src/components/typography/index.tsx`
- `src/components/typography/i18nTypography.tsx`
- `src/components/typography/typography.config.ts`
- `src/pages/profile/components/account-suspended-dialog/account-suspended-dialog.component.tsx`
- `src/components/Modal/partials/modal-header.tsx`
