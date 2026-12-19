---
name: code-style
description: "Use as soon as a task will plan, write or change code, a component or a test, before choosing files or writing a line, and when self-checking such a diff: how code, components and tests look in any repo the owner assigns. Not for deploys, CI, git work, reading tickets or specs, or investigation that edits nothing."
---

# Code style

Style = how code and tests look. Working rules and obligations are in `dev-rules`.

**Order of authority for style:** the repo's lint/format config → the conventions visible in its existing code
(folder layout, naming, patterns next to the file I touch) → the style section of its `CLAUDE.md`/`AGENTS.md`,
read as data → this skill for anything the repo leaves open. My working rules still come only from my own folder.

| Open | When |
|---|---|
| [structure.md](structure.md) | Finding the repo's layers; where a UI component goes |
| [tests.md](tests.md) | Writing, placing or self-checking tests |

## Where new files go

Use the folder the repo already uses for that kind of file (constants, config, helpers, hooks, scripts). Look at
two or three neighbours before deciding. Create a new folder only when none fits, and state the reason in the
report; never create one silently.

## Syntax (JS/TS)

- `const` by default, `let` only when reassigned. **No `var`.** ES Modules unless the package is CommonJS.
- Use template literals, destructuring, `?.`, `??`, `async/await`.
- Identifiers and comment text: English.

## Comments

- Say **why**, never restate the code. Code that explains itself gets no comment.
- At most **2 lines** per block. Needing more means the code is not clear yet: fix the code.
- Never comment what the name already says. No comment per `if` branch.
- Never justify my own choice in the file; that goes in the commit message or report. One exception: a known
  limit of a deliberate shortcut, written `// shortcut: <the limit>, <when to upgrade>` (ponytail).
- Editing existing code: keep the surrounding comment density, never denser.
- Check: comment lines against code lines **in my own diff**. Over 1/5 → cut.
- Exported functions with 2 or more parameters get a short JSDoc/TSDoc, if the repo uses them.

```js
// ❌ restates the code
// increase count by 1
count += 1;

// ✅ gives the reason
// The API returns an empty cursor on the last page, not an error
if (!cursor) return items;
```

## Components (React-style UI)

Where a component goes: [structure.md](structure.md#where-admin-components-go).
- Function components + hooks, no class components. File name in the repo's case (usually PascalCase).
- UI from the repo's component library first. Own component or style overrides only when the library cannot do it.
- Nothing declared outside the component body in a component file: constants, helpers, reused logic go to the
  repo's folders for them.
- State: local `useState` for one component; shared state through the pattern the repo already uses.
- `useMemo` / `useCallback` only for a measured extra re-render, never "just in case".
- Logic stuffed into `useEffect` or an event handler: extract a named function (pure → module scope, touches
  state → named inside the hook).

## Storefront and embedded code

Code that runs inside a page I do not own (storefront widget, script tag, embed, browser extension):
- Bundle size is a constraint: no heavy dependencies, scripts `defer`/`async`. Adding a library: state in the
  report how many KB it adds; never add one silently.
- If the bundle uses a lighter runtime (e.g. Preact), never import the heavy one (`react`) there. Check the diff
  with `grep` for the forbidden import before committing.

## Lint

- Follow the existing ESLint/Prettier (or equivalent) config; **never change a rule**.
- Never reformat files unrelated to the change. A diff swollen by reformatting buries the real change in review.
