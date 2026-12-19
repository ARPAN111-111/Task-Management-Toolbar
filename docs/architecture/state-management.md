# State Management Guidelines

- Keep ephemeral UI state (dropdowns, modal open flags) local to components.
- Lift shared task filters, selection, and toolbar state only as high as required.
- Derive counts and filtered lists instead of duplicating state values.
- Reset transient error messages when a user retries an action.

