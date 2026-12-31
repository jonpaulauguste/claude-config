# React testing

Existing project choices win.

- Vitest with React Testing Library.
- Find elements the way a user would: by role, label, then text. Use test IDs as a last resort.
- Use `userEvent` for interactions.
- Use `findBy` queries for content that appears later. No fixed delays.
- Mock API calls at the network level with Mock Service Worker.
- Test loading, empty and error states.
- Use Playwright for end-to-end tests of key flows.
