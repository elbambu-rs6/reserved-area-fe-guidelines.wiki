# Generic Form Pattern

This document describes the standard pattern for form hooks in this codebase.

Examples used:

- `use-recharge-form.ts`
- `use-set-self-exclusion-form.ts`
- `use-betting-limits-form.ts`

## Goal

Keep form logic predictable and colocated:

1. shape and type the form values
2. compute initial values
3. compute validation schema
4. implement submit behavior
5. expose Formik context helper

Default approach: start simple.

- Inline `initialValues` and `validateForm` when rules are straightforward.
- Extract `compute...` helpers only when logic becomes dynamic/country-dependent or needs cross-field orchestration.

## Simple hook structure (default)

Use this for common forms where values and validation are mostly static.

```ts
const baseSchema = z.object({
  amount: z.number().min(0, 'error.required'),
  method: requiredField,
  bonusCode: z.string().optional(),
});

type MyForm = Partial<z.infer<typeof baseSchema>>;

export function useMyForm() {
  const handleSubmit = async (formValues: MyForm) => {
    // mutation or navigation
  };

  return {
    initialValues: {
      amount: -1,
      method: undefined,
      bonusCode: '',
    },
    handleSubmit,
    validateForm: toFormikValidationSchema(baseSchema),
  };
}

export const useMyFormContext = () => useFormikContext<MyForm>();
```

## Computed hook structure (for complex cases)

Use this when initial values or validation depend on API data, route state, country rules, or cross-field checks.

```ts
const baseSchema = z.object({
  // fields...
});

type MyForm = Partial<z.infer<typeof baseSchema>>;

const computeInitialValues = (): MyForm => ({
  // defaults...
});

const computeValidationSchema = () => {
  const schema = baseSchema
    .extend({
      // field-level rules...
    })
    .superRefine((values, ctx) => {
      // cross-field rules via createIssuer
    });

  return toFormikValidationSchema(schema);
};

export function useMyForm() {
  const handleSubmit = async (formValues: MyForm) => {
    // side effects: navigation, mutation, step changes
  };

  return {
    initialValues: computeInitialValues(),
    handleSubmit,
    validateForm: computeValidationSchema(),
  };
}

export const useMyFormContext = () => useFormikContext<MyForm>();
```

## Simple vs computed

- Choose simple when values/constraints are static and local to the form.
- Choose computed when you need:
  - backend-driven limits
  - route/store-driven defaults
  - country/vendor branching
  - complex cross-field validation

## Patterns seen in real hooks

### 1) Dynamic initial values

- Compute from query/store/route state, not only constants.
- Keep fallback values explicit (`-1`, `''`, `false`) so UI state is deterministic.

Used in:

- `use-recharge-form.ts`: derives `amount`, `method`, `bonusCode` from route search and store.
- `use-betting-limits-form.ts`: derives current limits from responsible-gaming query.

### 2) Validation with zod + Formik adapter

- Define a base schema, then add custom rules with `superRefine`.
- Convert once with `toFormikValidationSchema(...)`.
- Use `createIssuer(ctx, 'fieldName')` for field-specific errors.

Used in:

- `use-set-self-exclusion-form.ts`: country-specific period constraints.
- `use-betting-limits-form.ts`: cross-field constraints (daily/weekly/monthly relationships).
- `use-recharge-form.ts`: dynamic min/max based on selected method and backend limits.

Simple variant (no compute helper):

```ts
const validateForm = toFormikValidationSchema(
  baseSchema.superRefine((values, ctx) => {
    const issueAmountError = createIssuer(ctx, 'amount');

    if (values.amount < 0) {
      issueAmountError('error.required');
    }
  }),
);
```

### 3) Country- and feature-specific branches

- Keep country branching in helper functions, not in UI components.
- Return the final schema/values from one place to keep the hook API stable.

Used in:

- `use-set-self-exclusion-form.ts`: separate PT/ES/FR schema branches.
- `use-betting-limits-form.ts`: FR has weekly-only logic.
- `use-recharge-form.ts`: ES document-validation constraints influence behavior.

### 4) Submit orchestration in the hook

- `handleSubmit` can:
  - call mutations
  - navigate
  - update wizard steps
  - trigger feedback
- Keep side effects in hook so components stay presentational.

Used in:

- `use-recharge-form.ts`: navigates to step2.
- `use-betting-limits-form.ts`: conditional mutation and confirmation step transition.
- `use-set-self-exclusion-form.ts`: delegates submit to injected callback.

### 5) Expose a typed Formik context hook

Always export a context helper for child components:

```ts
export const useMyFormContext = () => useFormikContext<MyForm>();
```

This avoids duplicated type annotations across nested form components.

## Quick examples

### A) Simple form example (inline)

```ts
export function useSimpleBonusForm(submitForm: (values: BonusForm) => void) {
  return {
    initialValues: {
      code: '',
      accepted: false,
    },
    handleSubmit: async (values: BonusForm) => submitForm(values),
    validateForm: toFormikValidationSchema(baseSchema),
  };
}
```

### B) Complex form example (computed)

```ts
const computeInitialValues = (search: SearchState): RechargeForm => ({
  amount: search.amount || -1,
  method: search.method,
  bonusCode: search.promoCode || '',
});

const computeValidationSchema = (maxAmount: number) =>
  toFormikValidationSchema(
    baseSchema.superRefine((values, ctx) => {
      const issueAmountError = createIssuer(ctx, 'amount');
      if (values.amount > maxAmount) {
        issueAmountError(`error.number.betweenMinMax.0.${maxAmount}`);
      }
    }),
  );
```

## Conventions

- Use `baseSchema` + `type MyForm = Partial<z.infer<typeof baseSchema>>`.
- Use `compute...` helper names for derivation logic.
- Return exactly:
  - `initialValues`
  - `handleSubmit`
  - `validateForm`
- Keep UI-only concerns out of hooks.
- Keep API and transformation concerns in the hook layer.

## References

- `src/pages/recharge-seu/hooks/use-recharge-form.ts`
- `src/pages/PlayResponsabilityPage/partials/SEU/self-exclusion/components/set-exclusion-modal/partials/exclusion-selection-step/hooks/use-set-self-exclusion-form.ts`
- `src/pages/PlayResponsabilityPage/partials/SEU/betting-limits/components/betting-limits-modal/hooks/use-betting-limits-form.ts`
