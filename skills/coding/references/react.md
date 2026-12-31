# React

Existing project choices win. These are defaults for new code.

## Tools
- TypeScript with Vite.
- Test with Vitest and React Testing Library.
- Use the package manager that matches the lockfile.

## Practices
- Use function components and keep each one focused.
- Keep state close to where it's used.
- Derive values during render instead of copying them into state.
- Use `useEffect` only to sync with something outside React.
- Give list items stable keys, not array indexes.
- Handle loading, empty and error states for every data request.
- Never put secrets in frontend code. Users can read it.
