# eslint-plugin-sanity

## 1.1.13

### Patch Changes

- @sanity-labs/groq-lint@1.4.5

## 1.1.12

### Patch Changes

- @sanity-labs/groq-lint@1.4.4

## 1.1.11

### Patch Changes

- @sanity-labs/groq-lint@1.4.3

## 1.1.10

### Patch Changes

- @sanity-labs/groq-lint@1.4.2

## 1.1.9

### Patch Changes

- @sanity-labs/groq-lint@1.4.1

## 1.1.8

### Patch Changes

- Updated dependencies [81c7a36]
  - @sanity-labs/groq-lint@1.4.0

## 1.1.7

### Patch Changes

- @sanity-labs/groq-lint@1.3.5

## 1.1.6

### Patch Changes

- @sanity-labs/groq-lint@1.3.4

## 1.1.5

### Patch Changes

- Updated dependencies [8d655ea]
  - @sanity-labs/lint-core@1.0.5
  - @sanity-labs/groq-lint@1.3.3
  - @sanity-labs/schema-lint@1.0.6

## 1.1.4

### Patch Changes

- Updated dependencies [32fff29]
  - @sanity-labs/lint-core@1.0.4
  - @sanity-labs/groq-lint@1.3.2
  - @sanity-labs/schema-lint@1.0.5

## 1.1.3

### Patch Changes

- Updated dependencies [a202095]
- Updated dependencies [644a1ac]
  - @sanity-labs/lint-core@1.0.3
  - @sanity-labs/groq-lint@1.3.1
  - @sanity-labs/schema-lint@1.0.4

## 1.1.2

### Patch Changes

- Updated dependencies [6528354]
  - @sanity-labs/groq-lint@1.3.0

## 1.1.1

### Patch Changes

- Updated dependencies [df10e1a]
  - @sanity-labs/groq-lint@1.2.0

## 1.1.0

### Minor Changes

- c67dde7: Add the `duplicate-projection-key` rule. It reports an error when one projection object writes the same key more than once, like `"body": image::richText(body)` followed by `body`, where only the last one is kept. Spreads and conditional spreads are not explicit keys, and nested objects are checked on their own. The ESLint plugin enables `sanity/groq-duplicate-projection-key` as an error in its `recommended` and `groq` configs.

### Patch Changes

- Updated dependencies [c67dde7]
  - @sanity-labs/groq-lint@1.1.0

## 1.0.12

### Patch Changes

- f2a88ac: Build with tsdown instead of tsup. Entry points, exports, `.d.ts` files and the `wasm` folder are unchanged; internal chunk file names differ, and built-in imports keep their `node:` prefix.
- 3ea987f: author: @452740336
  author: @Omission-create
  author: @rock2089
  author: @XananasX7

  Link each package's npm page to its README and the issue tracker.

- Updated dependencies [f2a88ac]
- Updated dependencies [3ea987f]
  - @sanity-labs/lint-core@1.0.2
  - @sanity-labs/groq-lint@1.0.11
  - @sanity-labs/schema-lint@1.0.3

## 1.0.11

### Patch Changes

- Updated dependencies [28ebc5f]
- Updated dependencies [4947f2c]
  - @sanity-labs/groq-lint@1.0.10

## 1.0.10

### Patch Changes

- @sanity-labs/groq-lint@1.0.9

## 1.0.9

### Patch Changes

- @sanity-labs/groq-lint@1.0.8

## 1.0.8

### Patch Changes

- @sanity-labs/groq-lint@1.0.7

## 1.0.7

### Patch Changes

- @sanity-labs/groq-lint@1.0.6

## 1.0.6

### Patch Changes

- 046db4e: Fix `invalid-type-filter` false positives for `_type` filters on array items (#27). Document filters (`*[...]`) are still validated against document types, while filters on arrays such as `content[_type == "imageBlock"]` are now validated against the member types allowed in that array (including inline object members and arrays reached through projections and dereferences). Comparisons whose context type cannot be determined from the schema are skipped.
- Updated dependencies [046db4e]
  - @sanity-labs/groq-lint@1.0.5

## 1.0.5

### Patch Changes

- @sanity-labs/groq-lint@1.0.4

## 1.0.4

### Patch Changes

- Updated dependencies [b7c3c9a]
  - @sanity-labs/lint-core@1.0.1
  - @sanity-labs/groq-lint@1.0.3
  - @sanity-labs/schema-lint@1.0.2

## 1.0.3

### Patch Changes

- @sanity-labs/groq-lint@1.0.2

## 1.0.2

### Patch Changes

- Updated dependencies [f1062e2]
  - @sanity-labs/groq-lint@1.0.1

## 1.0.1

### Patch Changes

- 8a4247d: Accept function (and identifier) `options.source` values for slug fields in `schema-missing-slug-source`, not only string paths. Model `options.source` with Sanity's exported `SlugSourceFn` and `Path` types.
- Updated dependencies [8a4247d]
  - @sanity-labs/schema-lint@1.0.1

## 1.0.0

### Major Changes

- 0742230: BREAKING CHANGE: Minimum Node.js version is now v22.3.0.

  BREAKING CHANGE: Explicit CommonJS builds have been dropped. All supported Node.js versions provide transparent CommonJS/ESM interop, so consumers can `require()` the published ESM directly.

  BREAKING CHANGE: WASM initialization is now handled automatically at import time, so the explicit init/availability APIs have been removed:
  - `@sanity-labs/groq-wasm`: removed `initWasm`, `isInitialized`, `lintAsync`, and `formatAsync`. Use `lint` and `format` directly.
  - `@sanity-labs/groq-lint`: removed `initLinter` and `isWasmAvailable`.
  - `@sanity-labs/prettier-plugin-groq`: removed `initWasmFormatter`, `isWasmFormatterAvailable`, and `createGroqPrinter`. The plugin can be used immediately after import with no async bootstrap.

### Patch Changes

- Updated dependencies [0742230]
  - @sanity-labs/schema-lint@1.0.0
  - @sanity-labs/groq-lint@1.0.0
  - @sanity-labs/lint-core@1.0.0

## 0.5.0

### Minor Changes

- c872504: Upgrade groq-wasm to latest version

### Patch Changes

- Updated dependencies [c872504]
  - @sanity-labs/lint-core@0.2.0
  - @sanity-labs/groq-lint@0.2.0
  - @sanity-labs/schema-lint@0.2.0

## 0.4.1

### Patch Changes

- 8c3b6be: docs: document schema-aware GROQ rules in README

  Added `groq-invalid-type-filter` and `groq-unknown-field` to the rules documentation. These schema-aware rules catch typos in `_type` filters and field projections by validating against your extracted schema.

## 0.4.0

### Minor Changes

- 06a5052: Rename all packages from `@sanity/*` to `@sanity-labs/*` scope

  This is a breaking change that renames all packages to the new npm organization:
  - `@sanity/lint-core` → `@sanity-labs/lint-core`
  - `@sanity/groq-wasm` → `@sanity-labs/groq-wasm`
  - `@sanity/groq-lint` → `@sanity-labs/groq-lint`
  - `@sanity/schema-lint` → `@sanity-labs/schema-lint`
  - `@sanity/groq-lsp` → `@sanity-labs/groq-lsp`
  - `@sanity/eslint-plugin` → `@sanity-labs/eslint-plugin`
  - `@sanity/prettier-plugin-groq` → `@sanity-labs/prettier-plugin-groq`

  To migrate, update your imports and dependencies:

  ```diff
  - npm install @sanity/eslint-plugin
  + npm install @sanity-labs/eslint-plugin
  ```

  ```diff
  - import sanity from '@sanity/eslint-plugin'
  + import sanity from '@sanity-labs/eslint-plugin'
  ```

### Patch Changes

- Updated dependencies [06a5052]
  - @sanity-labs/lint-core@0.1.0
  - @sanity-labs/groq-lint@0.1.0
  - @sanity-labs/schema-lint@0.1.0

## 0.3.0

### Minor Changes

- [`4fe5b19`](https://github.com/sanity-io/sanity-lint/commit/4fe5b19b296b0172532e0ce8a8321020a64f2e06) Thanks [@kmelve](https://github.com/kmelve)! - Rename package from `eslint-plugin-sanity` to `@sanity/eslint-plugin` for consistency with other `@sanity/*` packages.

  **Migration:** Update your imports and package.json:

  ```diff
  - npm install eslint-plugin-sanity
  + npm install @sanity/eslint-plugin
  ```

  ```diff
  // eslint.config.js
  - import sanity from 'eslint-plugin-sanity'
  + import sanity from '@sanity/eslint-plugin'
  ```

## 0.2.0

### Minor Changes

- [#20](https://github.com/sanity-io/sanity-lint/pull/20) [`73a4d57`](https://github.com/sanity-io/sanity-lint/commit/73a4d579c7579eca2ae5435fc5e9222261fd8f87) Thanks [@kmelve](https://github.com/kmelve)! - Add schema-aware linting support

  The ESLint plugin now reads `settings.sanity.schemaPath` and loads the schema to enable
  schema-aware GROQ rules:
  - `sanity/groq-invalid-type-filter` (error) - Catches typos in `_type == "typo"`
  - `sanity/groq-unknown-field` (warn) - Catches unknown fields in projections

  These rules silently skip if no schema is configured, so existing setups continue to work.

  **Setup:**

  ```js
  // eslint.config.js
  export default [
    ...sanity.configs.recommended,
    {
      settings: {
        sanity: {
          schemaPath: './schema.json', // relative to cwd
        },
      },
    },
  ]
  ```

  Generate `schema.json` with `npx sanity schema extract`.

### Patch Changes

- [#19](https://github.com/sanity-io/sanity-lint/pull/19) [`2192e6f`](https://github.com/sanity-io/sanity-lint/commit/2192e6fe32d46a8fe547660e52c900cf662df0d3) Thanks [@kmelve](https://github.com/kmelve)! - Export configs as arrays for easier spreading

  `sanity.configs.recommended` and `sanity.configs.strict` are now arrays,
  allowing users to use either syntax:

  ```js
  // Both of these now work:
  export default [...sanity.configs.recommended]
  export default [sanity.configs.recommended]  // ESLint flattens nested arrays
  ```

  This follows the convention used by other ESLint plugins and prevents the
  "is not iterable" error when users spread the config.

## 0.1.2

### Patch Changes

- [#17](https://github.com/sanity-io/sanity-lint/pull/17) [`1202aea`](https://github.com/sanity-io/sanity-lint/commit/1202aea418a5ba352c935ba945ddfeccea8f4cd3) Thanks [@kmelve](https://github.com/kmelve)! - Export configs as arrays for easier spreading

  `sanity.configs.recommended` and `sanity.configs.strict` are now arrays,
  allowing users to use either syntax:

  ```js
  // Both of these now work:
  export default [...sanity.configs.recommended]
  export default [sanity.configs.recommended]  // ESLint flattens nested arrays
  ```

  This follows the convention used by other ESLint plugins and prevents the
  "is not iterable" error when users spread the config.

## 0.1.1

### Patch Changes

- Updated dependencies [[`10068a2`](https://github.com/sanity-io/sanity-lint/commit/10068a2ab9b0f3fdc4a60e4f933b12f595e10115)]:
  - @sanity/lint-core@0.0.3
  - @sanity/groq-lint@0.0.3
  - @sanity/schema-lint@0.0.3

## 0.1.0

### Minor Changes

- [#13](https://github.com/sanity-io/sanity-lint/pull/13) [`7b96e0c`](https://github.com/sanity-io/sanity-lint/commit/7b96e0cdfdfd54fabcb94ff46a56fb17e92a7f62) Thanks [@kmelve](https://github.com/kmelve)! - Add support for `defineQuery()` function calls

  The ESLint plugin now detects and lints GROQ queries in `defineQuery()` calls,
  which is used by `next-sanity` and other Sanity packages.

  Supported patterns:
  - `defineQuery(\`\*[_type == "post"]\`)` - template literal argument
  - `defineQuery("*[_type == 'post']")` - string literal argument
  - `groq(\`...\`)` - groq function call (in addition to tagged templates)

  This is in addition to the existing `groq\`...\`` tagged template support.

## 0.0.3

### Patch Changes

- Updated dependencies [[`00b9e79`](https://github.com/sanity-io/sanity-lint/commit/00b9e79abc81e7f540a24aaa1892322718155d66)]:
  - @sanity/groq-lint@0.0.2
  - @sanity/lint-core@0.0.2
  - @sanity/schema-lint@0.0.2

## 0.0.2

### Patch Changes

- [#9](https://github.com/sanity-io/sanity-lint/pull/9) [`2349991`](https://github.com/sanity-io/sanity-lint/commit/2349991a8dd02029784bfcaba6c81aa67bf609e9) Thanks [@kmelve](https://github.com/kmelve)! - Add CommonJS export for ESLint compatibility

  The plugin now exports both ESM and CJS formats, fixing compatibility issues
  with ESLint configurations that use `require()` or FlatCompat.
