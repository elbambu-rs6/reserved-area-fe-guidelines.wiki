# Modal

`Modal` (`src/components/Modal/index.tsx`) is the base primitive for dialog overlays.

Recommended pattern in this codebase:

1. Create the modal UI as a normal React component using `<Modal>`.
2. Export a lazy version with `loadable(...)` in a separate `.loadable.tsx` file.

This keeps modal code split by feature and avoids loading every modal upfront.

## Primitive API

`Modal` props:

- `children: React.ReactNode` (required)
- `onClose?: () => void`
- `enableCloseOnEscKey?: boolean` (default: `false`)
- `preventCloseOnClickOutside?: boolean` (default: `false`)

Behavior from the primitive:

- Renders on top of the app through a modal injector.
- Locks page scroll while open.
- Supports outside-click close (unless prevented).
- Supports ESC close when enabled.

## Pattern

### 1) Base modal component (`*.component.tsx`)

```tsx
import { Box } from 'components/Box';
import { Button } from 'components/Button';
import { Modal } from 'components/Modal';
import { ModalHeader } from 'components/Modal/partials/modal-header';
import { ModalFooterTerziaryVariant } from 'components/Modal/partials/ModalFooterTerziaryVariant.component';
import { I18nTypography } from 'components/typography/i18nTypography';
import { Translate } from 'react-localize-redux';

type AccountSuspendedDialogProps = {
  onClose: () => void;
};

export default function AccountSuspendedDialog({
  onClose,
}: AccountSuspendedDialogProps) {
  return (
    <Modal onClose={onClose}>
      <ModalHeader
        i18nHeading="lbl.accountSuspendedModalHeading"
        onClose={onClose}
      />
      <Box padding={'16px'}>
        <I18nTypography
          as={'p'}
          variant="displayH3"
          id="lbl.accountSuspendedModalBody"
          margin={'0 0 16px'}
        />
        <I18nTypography variant="body" id="lbl.accountSuspendedModalTip" />
      </Box>
      <ModalFooterTerziaryVariant justify="flex-end">
        <Button onClick={onClose}>
          <Translate id="lbl.accountSuspendedModalCta" />
        </Button>
      </ModalFooterTerziaryVariant>
    </Modal>
  );
}
```

Reference: `src/pages/profile/components/account-suspended-dialog/account-suspended-dialog.component.tsx`

### 2) Loadable export (`*.loadable.tsx`)

```tsx
import React from 'react';
import loadable from 'utils/loadable';

export default loadable<React.ComponentType<{ onClose: () => void }>>(
  () =>
    import(
      /* webpackChunkName: "modal.profile.account-suspended-dialog" */ 'pages/profile/components/account-suspended-dialog/account-suspended-dialog.component'
    ),
);
```

Reference: `src/pages/profile/components/account-suspended-dialog/account-suspended-dialog.loadable.tsx`

## Usage in callers

Import and render the loadable version, not the raw component, when the modal is optional/on-demand:

```tsx
import AccountSuspendedDialog from 'pages/profile/components/account-suspended-dialog/account-suspended-dialog.loadable';


  const [isAccountSuspendedVisible, setIsAccountSuspendedVisible] =
    useAccountSuspendedDialog();


       {isAccountSuspendedVisible && (
          <AccountSuspendedDialogLoadable
            onClose={() => setIsAccountSuspendedVisible(false)}
          />
        )}
```

## Naming convention

Keep this structure for consistency:

- `my-modal.component.tsx`: modal content built with `<Modal>`
- `my-modal.loadable.tsx`: lazy wrapper with `loadable(...)`

Use a descriptive webpack chunk name when useful (especially for larger modals).