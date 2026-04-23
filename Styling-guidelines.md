# Box

`Box` is the base layout primitive of this codebase.

Use it as the default building block for spacing, sizing, positioning, and flex alignment before creating new wrappers. Most layout use cases should start from `Box`.

## Rule of thumb

If the need is layout, spacing, alignment, border, background, or positioning, start with `Box`.
If you notice repeated combinations, extract a component that extends `Box`.
Only use dedicated styled components for complex css where doing it with `Box` would be tedious and ruin readability

## Why

- Single API for common layout concerns (instead of ad-hoc styled divs).
- Composable: can be used directly or extended by other components.
- Strong typing with `BoxProps`.

`Box` is implemented in `src/components/Box/box.tsx` as a `styled.div` powered by styled-system.

## What `Box` supports

`BoxProps` combines:

- `LayoutProps` (`width`, `height`, `display`, etc.)
- `SpaceProps` (`margin*`, `padding*`)
- `FlexboxProps` (`justifyContent`, `alignItems`, `flexDirection`, etc.)
- `ColorProps` (`color`)
- `BackgroundProps` (`background`, `backgroundColor`)
- `BorderProps` (`border`, `borderRadius`, etc.)
- `PositionProps` (`position`, `top`, `left`, etc.)
- `gap?: string` (custom prop mapped to CSS `gap`)

## Usage guidelines

- Prefer `Box` for layout and spacing.
- Extend `Box` when you need a reusable visual pattern.
- Keep semantic HTML in mind: `Box` renders a `div`, so for semantic elements wrap/compose accordingly.

## Examples from the codebase

### 1) Basic flex row container

Used to align toolbar items:

```tsx
<Box display={'flex'} alignItems={'center'} height={'100%'}>
  ...
</Box>
```

Reference: `src/components/SignedInUserToolbar/partials/CompactVariant.component.tsx`

### 2) Header bar layout with spacing and background

Used in modal header:

```tsx
<Box
  display={'flex'}
  alignItems={'center'}
  height={'50px'}
  background={'var(--dialog-header)'}
  justifyContent={'space-between'}
  padding={'0 16px'}
>
  ...
</Box>
```

Reference: `src/components/Modal/partials/modal-header.tsx`

### 3) Components built on top of Box

`Flex` is just `Box` with `display: flex`:

```tsx
const Flex = styled(Box)`
  display: flex;
`;
```

Reference: `src/components/Flex/flex.tsx`

`Card` extends `Box` with visual styling and keeps layout props:

```tsx
const Card = styled(Box)`
  position: relative;
  border-radius: 10px;
  background-color: var(--paper);
`;
```

Reference: `src/components/Card/card.tsx`

### 4) Reusing Box typing in higher-level components

`Table` accepts `BoxProps` (excluding `color`) so callers can pass layout props:

```tsx
type Props = TableProps & Omit<BoxProps, 'color'>;
```

Reference: `src/components/Table/Table.component.tsx`

### 5) Responsive props directly on Box

For most responsive layout changes, prefer responsive object props on `Box`.

```tsx
<Box
  display={'flex'}
  flexDirection={{ _: 'column', lg: 'row' }}
  alignItems={{ _: 'flex-start', lg: 'center' }}
  gap={{ _: '8px', lg: '16px' }}
  width={{ _: '100%',md:'50%', lg: 'auto' }}
>
  ...
</Box>
```

Real usage pattern (responsive object props): `width={{ _: '100%', lg: '150px' }}`
