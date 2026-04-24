# Reproduction steps

**Bug:** `prettier-plugin-tailwindcss@0.7.3` silently breaks the chain with `@ianvs/prettier-plugin-sort-imports` when Prettier is invoked by the `prettier-vscode` extension on Windows. Imports are not sorted on save. The same project formatted from the CLI works correctly. Pinning `prettier-plugin-tailwindcss@0.7.2` also works correctly.

## Setup

```sh
pnpm install
```

(`npm install` / `yarn install` also fine — bug is not package-manager specific.)

Make sure VS Code has the **Prettier** extension (`esbenp.prettier-vscode`) installed and enabled.

## File to use for the test

[src/app/layout.tsx](src/app/layout.tsx)

The imports in that file are deliberately out of order. The comment at the top of the file explains the expected behavior. After formatting, imports should be grouped according to `importOrder` in [prettier.config.mjs](prettier.config.mjs).

---

## Step 1 — Reproduce the bug on v0.7.3 (current `package.json`)

1. Confirm `prettier-plugin-tailwindcss` is pinned to `0.7.3`:
2. Open [src/app/layout.tsx](src/app/layout.tsx) in VS Code.
3. Make a trivial edit (add a space, delete it) so the file is marked dirty.
4. **Save the file (Ctrl+S).** Format-on-save runs.
5. Observe:
   - ❌ **Imports are NOT sorted.** They stay in their original order.
   - ✅ Tailwind classes in the `className` strings _are_ sorted.
   - ✅ Base Prettier formatting (quotes, semicolons, whitespace) is applied.

Only the sort-imports plugin fails. Both other plugins run.

## Step 2 — Confirm the CLI works on the same v0.7.3

Still on `0.7.3`, run Prettier from the terminal:

```sh
pnpm format:fix
```

Observe:

- ✅ Imports in [src/app/layout.tsx](src/app/layout.tsx) ARE now correctly sorted.

Same project, same config, same version of every plugin — but the CLI works and the editor doesn't.

## Step 3 — Revert the file and downgrade to v0.7.2

1. `git checkout src/app/layout.tsx` (to get the unsorted imports back).
2. Install the previous version:
   ```sh
   pnpm add -D prettier-plugin-tailwindcss@0.7.2
   ```
3. **Reload VS Code** — Command Palette (Ctrl+Shift+P) → **Developer: Reload Window**.
   This is required: the Prettier extension caches plugin modules in memory, so the downgraded plugin binary isn't picked up until a full reload. Not reloading will result in the bug persisting (or "solved" if going from v0.7.2 back to v0.7.3).

## Step 4 — Confirm the bug is gone on v0.7.2

1. Open [src/app/layout.tsx](src/app/layout.tsx).
2. Dirty the file, save it.
3. Observe:
   - ✅ Imports are now sorted correctly on save.
   - ✅ Tailwind classes are sorted.
   - ✅ Base Prettier formatting is applied.

CLI continues to work as well (`pnpm format:fix`).

---

## Summary

| Version                             | VS Code save          | CLI (`prettier --write`) |
| ----------------------------------- | --------------------- | ------------------------ |
| `prettier-plugin-tailwindcss@0.7.3` | ❌ imports not sorted | ✅ imports sorted        |
| `prettier-plugin-tailwindcss@0.7.2` | ✅ imports sorted     | ✅ imports sorted        |

The regression was introduced between v0.7.2 and v0.7.3. See [v0.7.3 release notes](https://github.com/tailwindlabs/prettier-plugin-tailwindcss/releases/tag/v0.7.3).

## Environment

- OS: Windows 11
- Node.js: v24.x
- `prettier`: v3.8.3
- `prettier-plugin-tailwindcss`: v0.7.3 (broken) / v0.7.2 (working)
- `@ianvs/prettier-plugin-sort-imports`: v4.7.1
- `prettier-vscode` (`esbenp.prettier-vscode`): latest

## Root cause (proposed)

In `dist/index.mjs`, `findEnabledPlugin` compares loaded plugin names to expected package names using `String.includes` and `===`. When invoked via `prettier-vscode`, Prettier's plugins arrive with `plugin.name` set to the **native Windows file path** (with `\` backslashes), not the package name (with `/` forward slashes). The substring check silently fails and the sort-imports plugin is never chained.

Normalizing path separators before the comparison fixes it — a verified patch and full write-up is in the attached GitHub issue.
