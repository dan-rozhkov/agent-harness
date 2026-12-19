# CLAUDE.md

`@sideform/agent-harness`: client-side harness for a chat agent whose tools run in the browser. Extracted from Pen Editor.

Run `npm run lint`, `typecheck`, `test` and `build` before you call work done. Don't pipe them through `tail` and trust the exit code; check the output.

## Conventions

- `package.json` `exports` and `typesVersions` map each subpath to `dist/`; keep them in step when you add an entry point.
- Relative imports need the `.js` extension (NodeNext), also in tests.
- No app dependencies: no imports from Pen Editor, Zustand, Electron. `react` is a type-only import (optional peer). Tests must stay self-contained.
- `execute` must never throw or reject; `onExecuted` errors are swallowed.
- Release with release-please: use conventional commits on `main` (`feat:`, `fix:`). Don't edit the version or CHANGELOG by hand. Publishing runs only from `.github/workflows/release.yml`.
