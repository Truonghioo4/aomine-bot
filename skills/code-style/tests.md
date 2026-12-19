# Placing and writing tests

**When:** writing or editing tests; before committing. This file sets where tests live and how they look.
Test obligations (items 8, 10, 17, 19 and the line counts in the report) are in `dev-rules`
[reference](../dev-rules/reference.md#test-obligations); numbering is shared so item numbers stay valid.
Examples use Jest; with another runner apply the same rule with its equivalents.

## Where to put tests
1. Tests for `x.js` go in `x.test.js` next to it (or where the repo already keeps tests), inside
   `describe('<behaviour>')`; `x` is the module the test really calls (imported, not mocked).
2. Module has only `x.<topic>.test.js` files: write into the one mocking the same seam; none does → create `x.test.js`.
3. A second test file for the same module starts with `// test-split: <reason> — <one sentence>`, reason one of:
   `env` (different test environment) · `mock` (conflicting module-level mock sets, after trying
   `jest.isolateModules` or `jest.doMock` + `jest.resetModules`) · `tier` (emulator, integration) · `size`
   (main file over 1,000 lines, new file is a complete behaviour area).
4. Leave the test runner config unchanged. Another environment → environment docblock in a separate file per item 3.
5. Name test files after the module. Ticket and TC codes go in the `it` name or a comment.
6. A bug's regression test goes in the faulty module's test file, inside that behaviour's `describe`, with
   `// Regression: <TICKET> <one-line cause>` right above the `it`.
7. Reuse the target file's mocks and fixtures; per-test values via `mockResolvedValueOnce` / `mockReturnValueOnce`.

## How to write them

Compact, sufficient to prove every TC. Tests check visible behaviour (input → output, record written), not
implementation details (how often an internal function is called).

9. A TC is something to prove, not a count of `it()`. Group TCs by function called and assertion type; each group
   is one test or one table.
   - One test proving several TCs carries all codes: `it('TC-3 TC-7 <behaviour>')`.
   - TCs differing only in input: one `it.each` row each, code in the first column.
   - An `it.each` body never branches (`if`, `switch`) to pick a scenario: two branches, two tables.
11. A constant asserted equal to its own literal is **tautological**. Prove its value through the output of the
    function using it, numbers written per spec: limit → row `n` allowed + row `n+1` blocked; default → output of
    the function building a new record; list → one element in, one out, through the filter function.
12. Check wording through the output of the component or helper producing it. Changing a UI label: search the
    old text in the repo's automation and test-case docs; list affected assertion paths in the report.
13. Compare constants, tables, lists by `import` at runtime. File reads are for data only: locale JSON,
    fixtures, repo config files.
14. Contract guards are loops: iterate all of source A at runtime, match each entry against an independent source
    B (another locale, package, API surface), in the test file of the module holding A. Externally defined values
    (platform limits, prices): one table per domain, with a comment pointing to the source doc.
15. Tests call production functions. Logic in a controller is extracted into an exported helper for the test to import.
16. Component: one `<Component>.test.js` with `render<Component>(overrides)` at the top. Price, date, limit,
    fallback cases are `it.each` rows in the helper's test file; the component file keeps its own behaviour
    (double click, step change, API call then toast).
18. Each TC is proven at exactly one layer: the lowest holding the logic (helper, service). Controller, route,
    component: one success + one main error case for wiring. No imports from another package's internals.
20. Shared data and mocks: a `make<X>(overrides)` at the top of the file; each test writes only what differs.
    Any line repeated three or more times goes into it.

## Self-check before commit
- `git diff --diff-filter=A --name-only <base> -- '*.test.*'`: each new file is named after its module and, if a
  test of the same module already sits next to it, starts with a `// test-split:` line.
- `git diff <base> -- '*.test.*' | grep -nE 'readFileSync|expect\([A-Z_]{3,}\)\.(toBe|toEqual)'`: rewrite each
  output line per items 11 and 13, except contract guards per item 14.
- `git diff --stat <base> -- 'jest*.config.*' 'vitest*.config.*'` is empty.
- `git diff <base> -- '*.test.*' | grep '^+[^+]' | sed 's/^+[[:space:]]*//' | awk 'length > 30' | sort | uniq -c | awk '$1 >= 3'`:
  each output line goes into `make<X>` per item 20.
