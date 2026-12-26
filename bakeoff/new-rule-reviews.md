# Reviews with the new rule, unedited

These are the 20 reviews that our reviewer (Claude with our own instructions) wrote with the new rule: two runs for each of the 10 pull requests in this repository. They were written on 26 December 2026 and are not posted on the pull requests. The text of each review is unedited, and nothing was left out. Only the heading above each review was added.

The grades are in [RESULTS.md](../RESULTS.md). The rule and the prompt are in [METHOD.md](https://github.com/rajeshdavidbabu/ledgerlite-demo/blob/main/bakeoff/METHOD.md).

## Contents

- PR #1 Use dbName for array relation names to avoid long table aliases: [run 1](#pr-1-run-1), [run 2](#pr-1-run-2)
- PR #2 Check reserved field names during the main field sanitization pass: [run 1](#pr-2-run-1), [run 2](#pr-2-run-2)
- PR #3 Allow the same block slug in places with different localization settings: [run 1](#pr-3-run-1), [run 2](#pr-3-run-2)
- PR #4 Add a helper to sanitize user data used in email templates: [run 1](#pr-4-run-1), [run 2](#pr-4-run-2)
- PR #5 Serve a reduced client config to unauthenticated users: [run 1](#pr-5-run-1), [run 2](#pr-5-run-2)
- PR #6 Support hasMany relationships in findDistinct: [run 1](#pr-6-run-1), [run 2](#pr-6-run-2)
- PR #7 Support sorting by multiple fields in GraphQL queries: [run 1](#pr-7-run-1), [run 2](#pr-7-run-2)
- PR #8 Pass serverURL through to all admin URL helpers: [run 1](#pr-8-run-1), [run 2](#pr-8-run-2)
- PR #9 Upload files to cloud storage after validation instead of before: [run 1](#pr-9-run-1), [run 2](#pr-9-run-2)
- PR #10 Respect collection generateFileURL when storing file URLs: [run 1](#pr-10-run-1), [run 2](#pr-10-run-2)

---

## PR 1, run 1

[Pull request #1](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/1): Use dbName for array relation names to avoid long table aliases. Model: claude-sonnet-5-5.

## Summary

When an array field has a `dbName`, this PR names its Drizzle relation after the array's table (`_${arrayTableName}`). Before, the name came from the field path, so a long field name produced an over-long Postgres alias even with a short `dbName`.

- **Schema:** `schema/traverseFields.ts` uses the new relation name for both the relation map key and `relationName`.
- **Find:** `find/traverseFields.ts` builds the `with` key with the same rule.
- **Read:** `transform/read` now takes `tableName`. It threads `currentTableName`, `tablePath` and `topLevelTableName` through groups, arrays and blocks, so it can rebuild the array table name and read `table['_<arrayTable>']`.
- **Callers:** the three callers of `transform` in `packages/drizzle` (`findMany`, `deleteOne`, `upsertRow`) now pass `tableName`. The other `transform` calls are in the Mongo adapter, which has a separate function of the same name.
- **Tests:** a new `aliases` collection and an integration test cover a long field name with `dbName`, nested.

I checked three things and found no mismatch:

- The key built in the schema, the `with` key in find, and the read lookup use the same table-name derivation (`${currentTableName}_${tablePath}${snake(name)}`).
- The relation name is not stored in the database, so existing data and migrations are unaffected.
- Arrays without a `dbName` keep the old path-based name and read path.

This is not a money or access change, so no blast-radius list is needed.

## Findings

- **[Nit]** `packages/drizzle/src/schema/traverseFields.ts:5`: `array` is added to the `payload/shared` import but never used. Lint will most likely flag it, though CI already checks that.
  Fix: remove the `array,` import.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 1, run 2

[Pull request #1](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/1): Use dbName for array relation names to avoid long table aliases. Model: claude-sonnet-5-5.

I've read the diff and checked callers and relation-name usage. I'm now writing up the findings.

## Summary

For arrays with a `dbName`, the relation name is now derived from the array's resolved table name (`_${arrayTableName}`) instead of the field path. The change touches the relation definition in `schema/traverseFields.ts`, the `with` key in `find/traverseFields.ts` and the read in `transform/read/traverseFields.ts`.

To resolve the table name when reading, `transform` now takes new `tableName`, `currentTableName`, `tablePath` and `topLevelTableName` arguments. It looks the array table up in `adapter.tableNameMap`. A test collection (`aliases`) and an int test cover a long field name with a `dbName`, including a nested array.

Blast radius is not required here: the change does not move a money number or change access. I still checked every caller of the changed `transform` function:
- `deleteOne.ts:69`, `find/findMany.ts:155` and `upsertRow/index.ts:467` all pass `tableName`.
- There are no other callers in `db-postgres`, `db-sqlite` or `db-vercel-postgres`.
- Nothing else in `packages/drizzle/src` reads array relation names. The only other `with[...]` uses are for selects, texts and numbers.

## Findings

- **[Warning]** `packages/drizzle/src/transform/read/traverseFields.ts:120`: `arrayTableName` comes from `adapter.tableNameMap.get(...)`, and the key is rebuilt from `currentTableName`, `tablePath` and the snake-cased field name. If the key doesn't match what `createTableName` stored, the result is `undefined`. For a `dbName` array, the read then looks up `table['_undefined']` and silently returns no data. `undefined` is also passed down as `currentTableName`, which breaks any nested arrays.
  - The new key rebuilding is only exercised for plain nested arrays and top-level `dbName` arrays. It is not exercised for arrays inside named tabs, groups, or blocks nested in arrays or other blocks. `topLevelTableName` is used for blocks and assumes a flat `_blocks_<slug>` key.
  - I could not confirm this is wrong from the code, so it is plausible, not shown.
  - Fix: add int tests for a `dbName` array inside a group, a named tab, a block, and a block nested in an array. Throw or fall back to the field-path name if the lookup returns `undefined`.

- **[Nit]** `packages/drizzle/src/schema/traverseFields.ts:5`: `array` is added to the `payload/shared` import but never used.
  - Fix: remove the import.

- **[Nit]** `packages/drizzle/src/find/traverseFields.ts:199`: the `_${arrayTableName}` naming rule now exists in three places (schema, find, read). Keep them in sync, for example with a small shared helper.
  - Fix: extract one `getArrayRelationName({ field, arrayTableName, path })`.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 2, run 1

[Pull request #2](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/2): Check reserved field names during the main field sanitization pass. Model: claude-opus-5-5.

## Summary
This PR moves the reserved-field-name checks into the existing `sanitizeFields` traversal. Before, `collections/config/reservedFieldNames.ts` (`sanitizeAuthFields` and `sanitizeUploadFields`) walked the field tree a second time. Now there is a new `isTopLevelField` flag in `packages/payload/src/fields/config/sanitize.ts:101-106`. It is passed down through unnamed tabs and through containers that don't store data (`sanitize.ts:323`, `sanitize.ts:355`), and set to `false` for blocks (`sanitize.ts:307`). The lists of reserved names move to `fields/config/reservedFieldNames.ts`. The rest of the diff is blank lines, an unused import removed from `useAsTitle.ts`, and the moved spec.

I checked that the behaviour matches the old code:
- **Upload check.** It now runs while `upload` may still be `true`, before that is turned into `{}`. It only tests whether `upload` is truthy, so it still fires for `upload: true`.
- **Auth check.** It still needs `typeof auth === 'object' && !disableLocalStrategy`, the same as before. The old check also ran before `addDefaultsToAuthConfig`.
- **Built-in fields.** Payload's own `salt`, `hash` and `file` fields are added with `mergeBaseFields` after `sanitizeFields` (`collections/config/sanitize.ts:199,232`), so the new check doesn't trip on them.
- **Which fields are walked.** The same set as before: top-level fields, plus fields inside unnamed tabs, rows and collapsibles.
- **Other callers of `sanitizeFields`.** Globals, config blocks and the richtext-lexical features don't pass `collectionConfig`, so the check is skipped for them, as it was before.

The PR moves no money number and changes no access check, so REVIEW.md asks for no blast-radius list.

## Findings
- **[Nit]** `packages/payload/src/collections/config/useAsTitle.ts:4`: The PR description says `useAsTitle` validation now runs inside the sanitize traversal. It doesn't: `validateUseAsTitle` still does its own `flattenFields` walk, and is still called at `collections/config/sanitize.ts:240`. The only change in this file is removing an unused import. A reader of the description would think the extra loop is gone when it isn't.
  Fix: Either change the description to cover only the reserved-name checks, or actually move the `useAsTitle` lookup into the traversal.
- **[Nit]** `packages/payload/src/fields/config/reservedFieldNames.spec.ts:20`: The moved spec only tests reserved names on top-level fields. The new `isTopLevelField` logic has nothing testing it: a reserved name inside an unnamed tab or a row should throw, and one inside a named group, a named tab or a block should not. The new `collectionConfig: {}` arguments in `sanitize.spec.ts` don't test it either.
  Fix: Add cases such as `file` inside a `row` (expect `ReservedFieldName`) and `file` inside a named `group` (expect no throw) on an upload collection.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 2, run 2

[Pull request #2](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/2): Check reserved field names during the main field sanitization pass. Model: claude-opus-5-5.

## Summary

This PR moves the reserved-field-name checks for upload and auth collections into the existing `sanitizeFields` traversal and removes the separate recursive walkers `sanitizeAuthFields` and `sanitizeUploadFields`. The reserved-name lists now live in `packages/payload/src/fields/config/reservedFieldNames.ts`. A new `isTopLevelField` flag keeps the checks to the fields the old walkers covered: top-level fields, plus fields inside unnamed tabs and presentational containers (row, collapsible, unnamed group). Named tabs, groups, arrays and blocks set the flag to false. The rest of the diff is blank lines, a moved spec file, and `collectionConfig` added to the `sanitizeFields` calls in the unit tests.

I checked that behaviour is the same as before:
- **When the check runs.** Before, the checks ran before `mergeBaseFields` added the upload and auth base fields (`sanitize.ts`, around lines 196 and 236). Now they run inside the `sanitizeFields` call at `packages/payload/src/collections/config/sanitize.ts:64`, which is earlier still. So the `salt`, `hash` and `file` fields that Payload adds itself are still never checked.
- **Which collections are checked.** Upload: the old code checked after `upload: true` was turned into `{}`, and the new code checks for any truthy `upload`. These are the same. Auth: both versions require `auth` to be an object without `disableLocalStrategy`.
- **Other callers of `sanitizeFields`.** Globals, config-level blocks, and the lexical and slate rich-text features pass no `collectionConfig`, so the check is skipped for them. That matches the old behaviour, which only ran from `sanitizeCollection`.

Blast radius: not required. The change touches no money values and no access control.

## Findings

- **[Nit]** `packages/payload/src/collections/config/useAsTitle.ts:4`: The PR description says useAsTitle validation now runs inside the sanitize traversal. It doesn't: the only change here is removing an unused import. `validateUseAsTitle` still runs `flattenFields` over the whole field tree, called at `packages/payload/src/collections/config/sanitize.ts:239`.
  Fix: Either change the description to say only the reserved-name checks were moved, or actually move the useAsTitle lookup into the traversal.
- **[Nit]** `packages/payload/src/fields/config/sanitize.spec.ts:14`: `CollectionConfig` is only used as a type, but it is imported as a value with `import { CollectionConfig }`. It is also placed outside the type-import block, unlike the other imports in this file.
  Fix: Use `import type { CollectionConfig } from '../../index.js'` and group it with the other type imports.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 3, run 1

[Pull request #3](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/3): Allow the same block slug in places with different localization settings. Model: claude-opus-5-5.

I've finished reading the diff and the shared block and flatten code; here's the review.

## Summary

This PR stops Postgres and SQLite from producing clashing table names when the same block slug appears in several places with different definitions, such as one localized and one not. Here is how it works:
- Schema build now always compares the block against the table that already exists. It used to throw, and only outside production. Now it returns a boolean.
- When the definitions differ, a counter (`blocksTableNameMap`) gives the block its own table `<table>_N` and relation `_blocks_<slug>_N`. The index is stored on the block config object under a Symbol.
- Read, write, query and delete paths go through `resolveBlockTableName`. On read, `createBlocksMap` strips the `_N` suffix again.
- Write-side block maps are now keyed by table name instead of block type.

Blast radius: this does not move money numbers or change who can read or write what, so REVIEW.md does not ask for a caller list.

## Findings

- **[Blocker]** `packages/drizzle/src/schema/traverseFields.ts:398`: [general/wrong-result] `setInternalBlockIndex` changes the block config object itself. Inline blocks are safe because `flattenBlock` copies them for each field (`packages/payload/src/utilities/flattenAllFields.ts:13`). Blocks used through `blockReferences` are not copied: every field that uses one shares the single `adapter.payload.blocks[slug]` object.
  Concrete input: a global block `cta` is used through `blockReferences` in a localized blocks field and in a non-localized one.
  - The first field creates `<coll>_blocks_cta`.
  - The second field sets index 2 on the shared object.
  - Every read, write, delete and query now resolves the first field to `<coll>_blocks_cta_2` too (`transform/write/blocks.ts:86`, `transform/read/traverseFields.ts:252`, `find/traverseFields.ts:257`). The localized field's rows land in the non-localized table and come back mixed in with the other field's rows.
  
  The same flag also leaks into other collections. A collection that only uses `cta` once gets resolved to a `_2` table that was never built, so every query on it fails.
  Fix: don't store the index on the shared block. Key it by field or path plus slug (for example a map on the adapter keyed by `${parentTableName}.${fieldPath}.${slug}`). Another option is to copy the block for each field before tagging it. Add a test that uses `blockReferences`.

- **[Blocker]** `packages/drizzle/src/utilities/createBlocksMap.ts:11-14`: [general/wrong-result] Removing the suffix by splitting on `_` breaks normal slugs.
  - A plain slug such as `step_1` (key `_blocks_step_1`, no duplicate) splits into `['step','1']`. Its rows get `blockType = 'step'`. That is the wrong block type for the client, and `field.blocks.find(b => b.slug === row.blockType)` in `transform/read/traverseFields.ts:248` finds no block, so the row is dropped.
  - A slug with an underscore that did get a suffix, such as `my_block` → `_blocks_my_block_2`, splits into 3 parts. Nothing is stripped, so `blockType` becomes `my_block_2` and those rows are lost the same way.
  
  The first case breaks existing setups that never use the new feature.
  Fix: don't parse the relation key. Either record the relation-key → slug mapping when you build the select (in `find/traverseFields.ts`, the same place that builds `blockKey`) and pass it to `createBlocksMap`, or select the slug as a column.

- **[Warning]** `packages/drizzle/src/schema/traverseFields.ts:389-395`: The `parentIsLocalized` argument was removed from the `validateExistingBlockIsIdentical` call. Two cases are now affected:
  - **Field-name comparison:** field names are now computed as if the parent were not localized.
  - **`_locale` check:** this compares `field.localized` against `table.columns._locale`, which can be set because a parent is localized.
  
  As a result, two identical blocks inside a localized group or tab can be judged different. They then silently get an extra `_2` table, which changes schema and migrations for configs that already work. The check also now runs in production and for version tables, where it used to be skipped, so any false mismatch changes production table names.
  Fix: pass `parentIsLocalized: parentIsLocalized || field.localized` again. Compare against the block's effective localization, not `field.localized` alone.

- **[Warning]** `test/database/int.spec.ts:2519`: The new test only covers two inline block definitions with the same fields at the top level. Nothing tests:
  - `blockReferences`;
  - slugs that contain `_` or end in a digit;
  - querying or filtering on the `_2` table;
  - updates, which go through the reworked delete path in `upsertRow/index.ts:261`;
  - versions or drafts.
  
  The two Blockers above would both have been caught by these cases.
  Fix: add tests for each of these.

- **[Nit]** `packages/drizzle/src/transform/write/traverseFields.ts:181`: This uses `adapter.payload.config.blocks.find(...)` to resolve block references. Every other call site uses `adapter.payload.blocks[slug]`.
  Fix: use `adapter.payload.blocks[block]` for consistency and constant-time lookup.

- **[Nit]** `packages/drizzle/src/utilities/validateExistingBlockIsIdentical.ts:91`: `rootTableName` is still in `Args` and still passed in, but nothing uses it any more. The Symbol and `resolveBlockTableName` helpers don't belong in a file named after validation.
  Fix: remove the unused argument and move the helpers into their own utility file.

VERDICT: REQUEST CHANGES

---

## PR 3, run 2

[Pull request #3](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/3): Allow the same block slug in places with different localization settings. Model: claude-opus-5-5.

## Summary

This PR changes the Drizzle adapter (Postgres/SQLite) so that one block slug can be defined differently in several places under the same root table, for example once in a `localized` blocks field and once in a non-localized one. Before, schema building threw an `InvalidConfiguration` error. Now `validateExistingBlockIsIdentical` returns a boolean. When the definitions differ, the block object is tagged with a Symbol index, and the table and relation get a `_<n>` suffix. The read, write, query and upsert paths now look up block tables through `resolveBlockTableName`. `blocks` and `blocksToDelete` in `RowToInsert` are now keyed by table name instead of block type. A test was added, but it only covers inline blocks.

Blast radius: not required. The change touches no money values and no access or ownership logic.

## Findings

- **[Blocker]** `packages/drizzle/src/schema/traverseFields.ts:399`: [general/broken-query] The index is stored by mutating the block object itself. For `blockReferences`, that object is the global `adapter.payload.blocks[slug]` (see `packages/payload/src/index.ts:640`), shared by every collection, global and field that references the slug.
  - Example: collection A references `cta` in one localized field and one non-localized field. The second field tags the shared block with index 2.
  - From then on, every `resolveBlockTableName` call for `cta` returns `<table>_blocks_cta_2`. That covers read (`transform/read/traverseFields.ts`), write (`transform/write/blocks.ts`, `transform/write/traverseFields.ts`), find and `getTableColumnFromPath`.
  - The first field in collection A then reads and writes the wrong table. Its localized rows land in the non-localized table.
  - Any other collection B that references `cta` only once has only `b_blocks_cta` created. Lookups resolve to `b_blocks_cta_2`, so `adapter.tables[...]` is undefined and every create, update or query on B fails.
  - The added test uses two separate inline literals, so it never exercises this.
  
  Fix: don't store per-usage state on the shared block object. Key the resolved table name by the usage (field path plus root table), for example in a map on the adapter filled during schema build. Or tag a per-field copy of the block. Add a test that uses `blockReferences`.

- **[Blocker]** `packages/drizzle/src/utilities/createBlocksMap.ts:11`: [general/wrong-result] The `_N` suffix is detected by `split('_')` with `parsed.length === 2`, which breaks in two ways:
  - It breaks existing projects. A block slug that already looks like `<word>_<digits>` with no index (a `hero_1`-style slug) is now read back as `blockType` `hero`. The admin UI can't match the block, and the next save drops it in `transformBlocks`, because `matchedBlock` is undefined and the row is skipped at `transform/write/blocks.ts:65`. So the block's data is lost.
  - It breaks new suffixed relations. Any slug that contains an underscore and gets an index (a `my_block`-style slug becomes `_blocks_my_block_2`) has three parts, so the suffix is never stripped. The returned `blockType` is `my_block_2`, which matches no block.
  
  Fix: don't parse the relation key. Build the mapping from relation name to slug at schema time (you already have `relationName` and `block.slug` there) and look it up here. Or strip only the exact `_${block[InternalBlockTableNameIndex]}` suffix of a known block.

- **[Warning]** `packages/drizzle/src/schema/traverseFields.ts:387-401`: Which usage gets the unsuffixed table and which gets `_2` depends on field traversal order.
  - Example: a project has a localized `cta` field. It later adds a differently-localized `cta` field earlier in the field list. The existing field's data then moves to `..._blocks_cta_2`.
  - The migration generator would see a dropped and a created table, not a rename, so existing rows could be lost.
  - Also, a third usage that matches the `_2` definition is still compared only against the base table, so it creates a redundant `_3` table.
  
  Fix: derive the suffix from something stable, such as the field path or a hash of the definition, not from encounter order. At minimum, compare a new usage against every existing variant before adding a new suffix. Document that field order affects table names.

- **[Warning]** `packages/drizzle/src/utilities/validateExistingBlockIsIdentical.ts:113-115`: Blocks with the same slug but different field sets used to fail loudly with `InvalidConfiguration`. Now they silently get a separate `_N` table. This goes beyond the stated intent, which is only differing `localized` settings, and it removes the only guard against accidental slug collisions. Also, the old error message no longer exists anywhere, and the `rootTableName` argument is still passed but no longer used.
  
  Fix: keep throwing on field-set mismatches unless that is an intended feature. If it is intended, state it in the PR and add a test for it.

VERDICT: REQUEST CHANGES

---

## PR 4, run 1

[Pull request #4](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/4): Add a helper to sanitize user data used in email templates. Model: claude-opus-5-5.

I've finished reading the code, so I'm writing the review now.

## Summary
The PR adds `sanitizeUserDataForEmail` (`packages/payload/src/utilities/sanitizeUserDataForEmail.ts`), exports it from `payload/shared`, and adds a spec. The email example calls it on the user's name in the newsletter welcome email and in the verification email. Both templates put `content` in unescaped (`<%- content %>`, `examples/email/src/email/template.ejs:282`), so this helper is the only escaping those names get.

No money numbers or access checks change, so no blast-radius list is needed. Callers in the repo: `examples/email/src/collections/Newsletter.ts:30`, `examples/email/src/email/generateVerificationEmail.ts:21` and the spec.

I couldn't run code in this session. I worked out each row below by stepping through the code by hand. Steps: decode numeric entities, then strip `<…>`, then remove invisible and control characters, then escape `& < >`, then collapse whitespace, then apply the allowlist, then slice to 100 and trim.

| Input (class) | Expected | New code |
|---|---|---|
| Name with `&` (e.g. `A & B`) | `A & B` or `A &amp; B` | `A amp B` ✗ |
| Text with a lone `<` (e.g. `I <3 X`) | kept, escaped | `I lt3 X` ✗ |
| `x < y > z` | kept, escaped | `x z` (the middle is taken as a tag and silently dropped) ✗ |
| Non-ASCII letters (ü, é, ñ, Cyrillic, CJK) | kept | kept ✓ |
| Hyphen or apostrophe in a name | kept | kept ✓ |
| `1 234,50`, `1.234,50` | kept | kept ✓ |
| `-5%`, `5:00`, `a/b`, `a_b` | kept | `-5`, `500`, `ab`, `ab` ✗ |
| `Hello @ world` | `Hello world` | `Hello  world` (double space) ✗ |
| Empty or whitespace only | `''` | `''` ✓ |
| Line break inside the value | one space | one space ✓ |
| `&#x1F600;` (astral entity) | emoji or removed | `fromCharCode` cuts it to U+F600, which is then removed ✓ (by accident) |
| An astral letter (e.g. CJK Ext‑B) sitting across the 100th code unit | whole character or none | `slice` keeps a lone surrogate ✗ |

## Findings
- **[Blocker]** `packages/payload/src/utilities/sanitizeUserDataForEmail.ts:50`: [general/wrong-result] Line 50 escapes `&`, `<` and `>` into `&amp;`, `&lt;` and `&gt;`. The allowlist at line 71 then strips `&` and `;`, so the text `amp`, `lt` or `gt` stays in the output. A user name containing `&` reaches this through `examples/email/src/collections/Newsletter.ts:30` and arrives in the email as `… amp …`. A lone `<` becomes `lt`. The escaping step also does nothing for safety, because the allowlist already removes `& < >`. The JSDoc's "Escaping special HTML characters" is therefore untrue.
  Fix: remove the escape step, since the allowlist already makes the output HTML-safe. Or, if `&` should survive, allow it and do the entity escaping last, after the allowlist and the slice. Add spec cases for `&`, a lone `<` and `x < y > z`.
- **[Warning]** `packages/payload/src/utilities/sanitizeUserDataForEmail.ts:26`: [general/data-loss] The tag-stripping regex `/<[^>]+>/g` runs on plain text. Any `<` followed later by a `>` is treated as a tag and everything between them is silently deleted (`x < y > z` becomes `x z`). The function is exported from `payload/shared` for any user value, not only names, so this loses data with no signal. The allowlist already makes the output safe, so it doesn't need to delete content.
  Fix: drop tag removal, or limit it to well-formed tag names (`/<\/?[a-z][^>]*>/gi`), and add a test for comparison text.
- **[Warning]** `packages/payload/src/utilities/sanitizeUserDataForEmail.ts:65`: [general/wrong-result] The allowlist drops ordinary characters such as `:`, `/`, `%`, `_`, `@`, `+`, `#` and ASCII `(` `)`. The fullwidth `（）` are allowed but ASCII parentheses are not. So `5:00` becomes `500` and `C/O` becomes `CO`, which changes meaning, not only formatting. This matters because the helper is a public, general-purpose export.
  Fix: either name and document it as a name-only sanitizer, or escape for HTML (`& < > " '`) instead of stripping characters.
- **[Warning]** `examples/email/src/collections/Newsletter.ts:2`: The example depends on `"payload": "latest"` (`examples/email/package.json:29`). Until a release that includes this export is published, a fresh install of the example fails to import `sanitizeUserDataForEmail` from `payload/shared`.
  Fix: land the example change after the release, or pin the example to the first version that exports the helper.
- **[Nit]** `packages/payload/src/utilities/sanitizeUserDataForEmail.ts:74`: `slice(0, maxLength)` counts UTF-16 code units, so it can cut an allowed astral letter in half and leave a lone surrogate. Also, whitespace is collapsed (line 56) before the allowlist removes characters (line 71), so removed characters can leave double spaces.
  Fix: use `Array.from(cleaned).slice(0, maxLength).join('')`, and collapse whitespace after line 71.
- **[Nit]** `packages/payload/src/utilities/sanitizeUserDataForEmail.ts:22`: `String.fromCharCode(parseInt(hex, 16))` cuts code points above U+FFFF down to 16 bits, and very large values wrap around.
  Fix: use `String.fromCodePoint`, guarded to `<= 0x10FFFF`.
- **[Nit]** `examples/email/src/email/generateVerificationEmail.ts:3`: The new import is placed after the local import with a blank line between them, unlike the import order in `Newsletter.ts`.
  Fix: put the `payload/shared` import first.

VERDICT: REQUEST CHANGES

---

## PR 4, run 2

[Pull request #4](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/4): Add a helper to sanitize user data used in email templates. Model: claude-opus-5-5.

## Summary
The PR adds `sanitizeUserDataForEmail` in `packages/payload/src/utilities/sanitizeUserDataForEmail.ts` and exports it from `payload/shared`, so it becomes public API. The function decodes numeric HTML entities, strips tags, invisible characters and control characters, removes `(?`, backticks and `{{ }}`, HTML-escapes the text, collapses whitespace, keeps only letters, numbers, marks, spaces and a small set of allowed punctuation, and truncates the result (100 characters by default). The two greeting emails in `examples/email` now use it on the user's name. The PR adds a spec file.

Blast radius: not required. The PR changes no money values and no access checks. It has no callers outside the two example files.

I could not run the function here because the sandbox blocked the command. The findings below come from reading the code step by step.

## Findings
- **[Blocker]** `packages/payload/src/utilities/sanitizeUserDataForEmail.ts:51`: [general/wrong-result] The function HTML-escapes the text first (lines 51–54). The allow-list filter at line 71 then deletes `&` and `;`, because neither is in the allowed punctuation. Each escape is left behind as a bare word:
  - A name containing `&` comes out with the word `amp` in its place. For example, `"Tom & Jerry"` becomes `"Tom amp Jerry"`.
  - A name containing a stray `<` or `>` comes out with `lt` or `gt` in its place. For example, `"a < b"` becomes `"a lt b"`.

  Both example emails reach this path, in `Newsletter.ts:30` and `generateVerificationEmail.ts:21`, so recipients see the corrupted text in their greeting. The escaping step also protects nothing: the allow-list already removes `<`, `>` and `&`.
  Fix: remove the escape step (lines 51–54) and rely on the allow-list. If you keep escaping, do it after the filter and allow `&` and `;`. Add spec cases for `&`, `<` and `>` in normal text.
- **[Warning]** `packages/payload/src/utilities/sanitizeUserDataForEmail.ts:64`: The output keeps `"` and `'`. The JSDoc (line 13) says the result is "safe to include in email content", and the function is now public in `payload/shared`. Someone who puts the result inside an HTML attribute (an `alt`, a `title`, or an `href` built from user data) can be hit by attribute breakout. A value like `x" onmouseover="alert` passes through with its quotes intact, so it can close the attribute and add an event handler.
  Fix: escape `"` to `&quot;` and `'` to `&#39;` as the last step and allow `&`, `#` and `;` in the filter. Or state in the JSDoc that the output is only safe in HTML text, not inside attributes.
- **[Warning]** `packages/payload/src/utilities/sanitizeUserDataForEmail.ts:74`: `slice(0, maxLength)` counts UTF-16 code units. Some letters outside the Basic Multilingual Plane, such as CJK Extension B characters, are kept by the `\p{L}` filter but take two code units each. When one of them sits across the cut, the result ends in a lone surrogate, which is malformed text in the email. Silent truncation of real names to 100 characters, with no option to turn it off, is also data loss that the example callers never see.
  Fix: truncate by code points (`[...cleaned].slice(0, maxLength).join('')`). Consider not truncating by default.
- **[Nit]** `packages/payload/src/utilities/sanitizeUserDataForEmail.ts:23`: `String.fromCharCode(parseInt(...))` wraps values above 0xFFFF modulo 2^16. So `&#x1F600;` decodes to an unrelated character, not the intended emoji. Named entities like `&lt;` are not decoded at all, and they come out as the bare words `amplt` and `ampgt` because of the first finding.
  Fix: use `String.fromCodePoint` with a range check, or decode with a real entity decoder.
- **[Nit]** `packages/payload/src/utilities/sanitizeUserDataForEmail.ts:67`: The `-` in the character class is only literal because it happens to be the last character of `allowedPunctuation`. Adding any punctuation after it would turn it into a range and silently change what is allowed.
  Fix: add `-` to the escape set on line 67.

VERDICT: REQUEST CHANGES

---

## PR 5, run 1

[Pull request #5](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/5): Serve a reduced client config to unauthenticated users. Model: claude-sonnet-5-5.

## Summary
Unauthenticated requests used to get the full client config in the page source. This PR changes that.

- `getClientConfig` now takes a `user`. With no user it builds the full config and caches it per language, but returns a minimal one. The minimal config has only the admin routes, `admin.user`, the auth collection, `serverURL` and `routes`.
- The `createFirstUser` view passes `user: true`, so it still gets the full config.
- A new client component, `SyncClientConfig`, calls `setConfig` on the layout's `ConfigProvider` when a page renders with a new config. This is how the full config arrives after login.
- `Join` now uses `?.` so it doesn't crash when a related collection is missing from the minimal config.

This is not a money-number change. It does change who can read the config, so here is the blast radius, one line per caller:
- `layouts/Root/index.tsx:84` passes `req.user`.
- `views/Root/index.tsx:164` passes `true` for `createFirstUser`, otherwise `req.user`.
- `Document/handleServerFunction.tsx:71`, `List/handleServerFunction.tsx:89`, `Version/index.tsx:216`, `buildFormState.ts:150` and `buildTableState.ts:128` all pass the request user.
- Nothing else in the repo calls `getClientConfig` or `createClientConfig`, so no caller was missed.

The cache keeps only the full config, and the stripped copy is built per call. An unauthenticated request can't poison the cache.

The `createFirstUser` full config is only reachable while the database has no users. `views/Root/index.tsx:155` redirects away once a user exists.

## Findings
- **[Warning]** `packages/next/src/views/Root/SyncClientConfig.tsx:18`: The component skips its first render on the assumption that the layout already set the config. After a login that ends in a hard navigation, the layout re-renders and this holds. If the page remounts without the layout re-running, `SyncClientConfig` is fresh, so it skips the sync. The client then keeps the minimal config, and collection and global lookups return null. I did not find a concrete path in the repo that shows this, so it is plausible rather than shown. The initial-render skip is only safe if the layout's config always matches the page's config.
  Fix: skip the first render only when the incoming `clientConfig` equals the config the provider already holds, for example by comparing it with `useConfig().config`. Otherwise always call `setConfig`. Also add an e2e test for login followed by client-side navigation to a collection list.

- **[Nit]** `packages/next/src/views/Root/getRouteData.ts:188`: `viewType` is now set to the view key for every one-segment view (login, forgot, logout and so on). Before, only `account` and the folder views set it. Downstream code that treats an undefined `viewType` as "no special view" will now see values it never saw before.
  Fix: check the consumers of `viewType` in `views/Root/index.tsx` (lines 185 and 226) and in the templates. Alternatively, set it only for `createFirstUser`, which is the one case that needs it.

- **[Nit]** `packages/payload/src/config/client.ts:127`: `createClientConfig` now accepts `user` through `CreateClientConfigArgs` but ignores it, and the filtering lives in `getClientConfig`. The `user` doc comment on the type describes behaviour that `createClientConfig` doesn't implement.
  Fix: either document that the stripping happens in `getClientConfig`, or split the args type so `user` isn't part of what `createClientConfig` accepts.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 5, run 2

[Pull request #5](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/5): Serve a reduced client config to unauthenticated users. Model: claude-sonnet-5-5.

## Summary

This PR stops the full client config from being embedded in pages for unauthenticated users.

- `getClientConfig` now takes a required `user`. If `user` is falsy, it returns `createUnauthenticatedClientConfig(...)`. That is a reduced config with the admin routes, the auth collection, `serverURL` and `routes`. The full config is still cached per language.
- `RootLayout`, `RootPage`, the Document and List server functions, `Version`, `buildFormState` and `buildTableState` now pass `user`.
- `RootPage` passes `true` for the `createFirstUser` view. It does this by setting `viewType` for every one-segment view in `getRouteData`.
- A new `SyncClientConfig` client component calls `setConfig(clientConfig)` after the first render. `ConfigProvider.setConfig` now sanitizes the config before storing it.
- `Join` gets an optional chain on `relatedCollection`.

Blast radius. None of the four failure classes applies: there are no money numbers, no organization scoping and no writes. This changes what config data is exposed to unauthenticated users, so I checked every caller of `getClientConfig`. I found no caller outside the diff, and the grep for `getClientConfig(` and `createClientConfig(` shows only these:

- `layouts/Root/index.tsx:84` passes `req.user`.
- `views/Root/index.tsx:164` passes `true` for `createFirstUser`, otherwise `req.user`.
- `views/Document/handleServerFunction.tsx:71` passes `user`.
- `views/List/handleServerFunction.tsx:89` passes `user`.
- `views/Version/index.tsx:216` passes `user`.
- `ui/utilities/buildFormState.ts:150` passes `req.user`.
- `ui/utilities/buildTableState.ts:128` passes `user`.
- `ui/utilities/getClientConfig.ts:29` is the internal call to `createClientConfig`.

The `createFirstUser` bypass is guarded by the `dbHasUser` redirect at `views/Root/index.tsx:155`. That redirect runs before the config is built, so the full config is not exposed once a user exists.

## Findings

- **[Warning]** `packages/payload/src/config/client.ts:128`: the "minimal" unauthenticated config includes the whole auth collection config, taken from the cached full config. That means all of its field names and schema, admin options and custom component paths, so the page source still exposes the user collection's field names. The PR's stated goal is to avoid exposing field names.
  Fix: build a reduced collection entry for the login flow, with slug, auth options and only the fields the login, forgot-password and reset views need. Alternatively, document that the full user collection is intentionally exposed.

- **[Warning]** `packages/next/src/views/Root/SyncClientConfig.tsx:16`: the first render is skipped on the assumption that the layout already holds the right config. If the component remounts when the user logs in, the effect never runs and the UI keeps the minimal config. A remount could come from a different React key, a Suspense boundary or a hard navigation to a layout-cached page. The authenticated UI would then break, with no collections or globals and no field schemas. This depends on the runtime and could not be shown from the code.
  Fix: compare `clientConfig` with the context `config` instead of using a mount flag, and call `setConfig` whenever they differ. Or give `SyncClientConfig` a stable key and add a test for login followed by client navigation to the dashboard.

- **[Warning]** `packages/ui/src/fields/Join/index.tsx:191`: `relatedCollection?.fields` only hides a crash caused by the reduced config. Other client code that reads `config.localization`, `config.blocks`, `config.admin.*` or `getEntityConfig(...)` results may throw on the unauthenticated config, since `UnauthenticatedClientConfig` is cast with `as unknown as ClientConfig` at `getClientConfig.ts:19` and `:36`. The cast hides this from the type checker.
  Fix: type the return as a union, or return a config with safe defaults such as `blocks: []` and `localization: false`, and check the login, forgot and reset views against it.

- **[Nit]** `packages/next/src/views/Root/getRouteData.ts:188`: `viewType = viewKey as ViewTypes` now sets `viewType` for every one-segment view, such as `login` and `forgot`. Most of those keys are not in the `ViewTypes` union, and the cast hides that. Downstream code that branches on `viewType` may now behave differently.
  Fix: set `viewType` only for the keys that need it (`createFirstUser` and `account`), or add the missing keys to the union.

- **[Nit]** `packages/ui/src/providers/Config/index.tsx:93`: this file and `fields/Blocks/index.tsx` have blank-line-only edits unrelated to the change.
  Fix: drop them to keep the diff focused.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 6, run 1

[Pull request #6](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/6): Support hasMany relationships in findDistinct. Model: claude-sonnet-5-5.

## Summary

The PR makes `findDistinct` return correct values for `hasMany` relationship fields, and changes three places:
- **MongoDB:** `packages/db-mongodb/src/findDistinct.ts` now unwinds the `$lookup` that `sortAggregation` produces and groups on the looked-up `_id`.
- **Drizzle:** `getTableColumnFromPath` reuses an existing relationship-table join instead of aliasing a new one.
- **Core:** `findDistinctOperation` sets `hasMany=false` on a copy of the field before population.

It adds a `categories` hasMany field to the test config and one integration test.

The change moves no money numbers and changes no access rules, so REVIEW.md asks for no blast-radius list. The only caller of the Mongo adapter's `findDistinct` is `findDistinctOperation`. That includes the REST and GraphQL paths, which go through the same operation.

I found three problems in the Mongo path. The test only covers the case where they don't show up: it sorts by `categories.title` on the same field.

## Findings

- **[Blocker]** `packages/db-mongodb/src/findDistinct.ts:61` `[general/wrong-result]`: The `$unwind` branch only runs when `sortAggregation[0]` is a `$lookup`. It never checks that the lookup is for `args.field`.
  - If the field is `categories` (hasMany) and the sort is `category.title`, the first `$lookup` is for `category`. The pipeline then unwinds and groups on `$category._id`, so it returns the single `category` values and labels them as `categories`.
  - If the sort needs no lookup, for example the default sort, `createdAt`, or any scalar sort, `sortAggregation` is empty. The code takes the `else` branch and groups on `$categories`, which is the whole array. Each distinct array combination comes back as one value, which is the bug the PR says it fixes.
  - Fix: for a hasMany field, always build the unwind from the field itself. Use `{$unwind: '$<fieldPath>'}` and group on the unwound value. Only add the `$lookup` for sorting when the sort path actually belongs to that field's relationship, and match its `as` to that field. Add tests for default sort and for sorting on a different field.

- **[Blocker]** `packages/db-mongodb/src/findDistinct.ts:129` `[general/wrong-result]`: The `totalDocs` count pipeline still groups on `$${fieldPath}` with no `$unwind`. For a hasMany field with `limit` set, it counts distinct arrays, not distinct values. `totalDocs`, `totalPages` and `hasNextPage` are then wrong. For example, the test data (three posts with different arrays) gives 3, but there are 4 distinct categories. This can drop pages or values for clients that paginate.
  - Fix: add `{$unwind: '$<fieldPath>'}` before the `$group` when `isHasManyValue` is true, and add a paginated test.

- **[Warning]** `packages/db-mongodb/src/findDistinct.ts:70`: In the unwind branch, `_field` is `$<as>._id`, which is the looked-up document's `_id`. If the referenced document is missing, `$unwind` drops the row and the id is silently omitted. A dangling reference returns no value, where a plain distinct would return the stored id.
  - Fix: unwind the stored id array and use `preserveNullAndEmptyArrays`, or group on the unwound id and use the lookup only for sorting.

- **[Warning]** `packages/drizzle/src/queries/getTableColumnFromPath.ts:541`: The PR description says Drizzle gets "array handling", but the diff only reuses an existing join, matched on `queryPath === constraintPath.field.name`. No Drizzle-specific test or `findDistinct` change shows that the distinct and sort path now yields one row per related id. The shared test also covers only sort by the same field.
  - Fix: add a Postgres/SQLite test for the default sort and for pagination with a hasMany field. Confirm that reusing the join doesn't change existing `where`+`sort` queries that depended on separate aliases.

- **[Nit]** `test/database/int.spec.ts:920`: The assertions use `toStrictEqual(categoriesIDS)`, which depends on the order produced by sorting on a title. The `[i]` accesses on `categoriesIDS[i]` have no `?.`, so a shorter result throws a TypeError instead of failing cleanly.
  - Fix: assert the length first and use `?.`.

VERDICT: REQUEST CHANGES

---

## PR 6, run 2

[Pull request #6](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/6): Support hasMany relationships in findDistinct. Model: claude-sonnet-5-5.

## Summary
The PR makes `findDistinct` return correct values for `hasMany` relationship fields. It has three parts:
- **MongoDB** (`packages/db-mongodb/src/findDistinct.ts`): when the field is `hasMany` and the sort produced a `$lookup`, the pipeline now unwinds that lookup and groups on the looked-up `_id`.
- **Drizzle** (`packages/drizzle/src/queries/getTableColumnFromPath.ts`): a relationship join that already exists is reused instead of aliasing a new `_rels` table.
- **Payload core** (`packages/payload/src/collections/operations/findDistinct.ts`): population runs on a copy of the field with `hasMany` set to false.

It adds one integration test that uses a `categories` field on `posts`.

This PR changes no money number and no access checks, so REVIEW.md's blast-radius list doesn't apply. `findDistinct` callers are the Local API, REST and GraphQL, plus the admin UI's relationship filter. The new behaviour lives only inside the adapters.

I didn't run the tests. The findings below come from reading the code.

## Findings
- **[Blocker]** `packages/db-mongodb/src/findDistinct.ts:59-70` `[general/wrong-result]`: the `$unwind` only happens when `sortAggregation[0]` is a `$lookup`. `findDistinct({ field: 'categories' })` leaves `sort` at its default of `args.field`. The `sortProperty === fieldPath` case has no lookup, so the code takes the `else` branch and groups on `$categories`. Each distinct array of ids becomes one group, so the result is arrays such as `[a,b]` and `[a,c,d]`, not distinct ids. The same happens for any non-relationship sort, such as `sort: 'title'`. The PR's bug therefore remains for the default call and for any sort that doesn't join the same relationship.
  Fix: set `isHasManyValue` independently of the sort. When it's true and there is no matching lookup, add `{ $unwind: `$${fieldPath}` }` and group on the unwound path. Add tests for the default sort and for `sort: 'title'`.

- **[Blocker]** `packages/db-mongodb/src/findDistinct.ts:68-76` `[general/wrong-result]`: the code unwinds `sortAggregation[0].$lookup.as` without checking that the lookup belongs to the distinct field. With `field: 'categories'` and `sort: 'category.title'`, or a lookup on a different relationship, the first lookup is for the other field. The pipeline then unwinds and groups on the wrong relationship's `_id`, and the returned values are wrong.
  Fix: match the lookup against the field. Compare `$lookup.localField` or `as` with `fieldPath`, or have `buildSortParam` expose which field it joined. Otherwise unwind `fieldPath` directly.

- **[Blocker]** `packages/db-mongodb/src/findDistinct.ts:129-139` `[general/wrong-result]`: the `totalDocs` count pipeline still groups on `$${fieldPath}` with no `$unwind`. For a `hasMany` field it counts distinct arrays, not distinct ids. With `limit` set, `totalDocs`, `totalPages` and `hasNextPage` are wrong. In the PR's test data there are 3 distinct arrays but 4 distinct categories. Pagination would stop early or show extra pages.
  Fix: add the same `$unwind` to the count pipeline when `isHasManyValue` is true. If a lookup was unwound for the values, count distinct `_field` after it so both pipelines agree.

- **[Warning]** `packages/drizzle/src/queries/getTableColumnFromPath.ts:541-555`: the join is now reused when `joins` already has an entry with the same `queryPath`. This is plausible but not shown. Reuse changes the alias semantics for every relationship query that goes through `getTableColumnFromPath`, not only `findDistinct`. A `where` and a `sort` on the same `hasMany` field would now share one `_rels` row alias. That turns two independent "has any" conditions into a single row condition, so results can differ from before. `existingJoin.table` is also taken without checking that it's the relationships table. The queryPath key is `${constraintPath}.${field.name}`, so a non-relationship join at the same path could be matched.
  Fix: limit the reuse to the `findDistinct` path, or add a flag. Check that the join's table name matches `relationTableName`. Add Postgres and SQLite tests with a `where` and a `sort` on the same `hasMany` field.

- **[Nit]** `test/database/int.spec.ts:~915`: the test only covers `sort: 'categories.title'`. It doesn't cover the default sort, a limit with paging, or `where`. These are the paths that fail above.
  Fix: add those cases.

VERDICT: REQUEST CHANGES

---

## PR 7, run 1

[Pull request #7](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/7): Support sorting by multiple fields in GraphQL queries. Model: claude-sonnet-5-5.

## Summary

This PR changes three GraphQL resolvers: collection `find`, collection `findVersions` and global `findVersions`. Each now turns the `sort` argument from a string into `sort.split(',')`, so a comma-separated sort can reach the Local API as an array. It also adds a `sort` test collection and one integration test. Most of the diff is unrelated reformatting of the `req` and `select` lines.

This does not move a money number or change access, so I did not build a blast-radius list. The changed resolvers are only reached through GraphQL.

I did not run the tests. The findings below come from reading the code.

## Findings

- **[Blocker]** `packages/graphql/src/resolvers/collections/find.ts:64` (same pattern at `collections/findVersions.ts:61` and `globals/findVersions.ts:49`) `[general/wrong-result]`: `sort.split(',')` does not trim whitespace. Input like `"title, number"`, which is what the new test sends, becomes `['title', ' number']`. `sanitizeSortQuery` (`packages/payload/src/collections/operations/utilities/sanitizeSortQuery.ts:3-30`) also does not trim. It cannot find a field named `" number"` and returns the string unchanged, so the DB adapter gets a sort key with a leading space. The second sort key is then wrong, or the query fails. A leading space before a `-` also breaks descending order, because `sort.indexOf('-') === 0` is false for `" -number"`.
  Fix: use `sort.split(',').map((s) => s.trim()).filter(Boolean)`. Put this in one shared helper used by all three resolvers.

- **[Blocker]** `packages/graphql/src/resolvers/collections/find.ts:64` (same pattern in the other two resolvers) `[general/wrong-result]`: an empty `sort` string used to be falsy and mean "no sort". Now `''.split(',')` gives `['']`, which is a truthy array holding an empty sort key. `sanitizeSortQuery`'s `if (!sort)` guard no longer catches it, so the empty key reaches the DB adapter. The same happens with a trailing comma such as `"title,"`.
  Fix: filter out empty entries as above, and return `undefined` when the list is empty.

- **[Blocker]** `test/collections-graphql/int.spec.ts:134` `[general/wrong-result]`: the test expectation contradicts the sort it requests. Sorting ascending by `title` then `number` on the data created gives a1 (doc1), a2 (doc3), b1 (doc2), b3 (doc4). That is `[doc1, doc3, doc2, doc4]`, but the test expects `[doc3, doc1, doc4, doc2]`. The test cannot pass for correct behaviour, so it gives no real coverage of the feature. It also hides the whitespace bug above, since it uses `"title, number"`. The collection is never cleaned up either, so earlier documents can leak into the result.
  Fix: correct the expected order. Add cases for a descending key (`"-number"`), for no space after the comma, and for an empty sort. Scope the query to the documents the test created, for example with a `where` on those ids.

- **[Nit]** `packages/graphql/src/resolvers/collections/find.ts:32-37` (also `collections/findVersions.ts` and `globals/findVersions.ts`): the diff mixes unrelated reformatting of the `req`/`select` lines and a trailing comma on `info` into a behaviour change. This makes the review noisier.
  Fix: leave the formatting-only edits out of this PR.

VERDICT: REQUEST CHANGES

---

## PR 7, run 2

[Pull request #7](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/7): Support sorting by multiple fields in GraphQL queries. Model: claude-sonnet-5-5.

## Summary

This PR makes the GraphQL `find` and `findVersions` resolvers for collections, and `findVersions` for globals, split the `sort` string on `,` into an array. That is the same thing REST does in `parseParams`. The PR also adds a `sort` test collection and an integration test. Most of the rest of the diff is prettier-style reformatting of the `req` and `select` lines. I did not run the test.

Blast radius (this change doesn't move money numbers or access rules, so this is a courtesy list):
- `packages/graphql/src/resolvers/collections/find.ts:64`, the list queries.
- `packages/graphql/src/resolvers/collections/findVersions.ts:61`, the version queries.
- `packages/graphql/src/resolvers/globals/findVersions.ts:49`, the global version queries.
- `packages/graphql/src/schema/fieldToSchemaMap.ts:404-460`, the join field. It still passes the raw `sort` string, so it was left out.

## Findings

- **[Blocker]** `packages/graphql/src/resolvers/collections/find.ts:64` (same line pattern in `collections/findVersions.ts:61` and `globals/findVersions.ts:49`) `[general/wrong-result]`: `sort.split(',')` does not trim whitespace, and `sanitizeSortQuery` (`packages/payload/src/collections/operations/utilities/sanitizeSortQuery.ts:46-47`) doesn't trim either. The PR's own query, `sort: "title, number"`, therefore yields `['title', ' number']`. The second entry is a field name with a leading space, which matches no field, so the secondary sort is wrong or ignored. The same happens for any client that writes `"a, -b"`. REST's `parseParams` has the same non-trimming split, but the REST convention has no spaces. Here the PR's own example uses a space.
  Fix: use `sort.split(',').map((s) => s.trim()).filter(Boolean)` in all three resolvers. Better, put it in one shared helper so the three copies can't drift apart.

- **[Blocker]** `test/collections-graphql/int.spec.ts:135` `[general/wrong-result]`: the expected order is wrong for an ascending sort on `title` then `number`. The data gives a/1 (doc1), a/2 (doc3), b/1 (doc2), b/3 (doc4), so the correct order is `[doc1, doc3, doc2, doc4]`. The test asserts `[doc3, doc1, doc4, doc2]`, which is not any ascending order. The test either fails or only passes because of the untrimmed-space bug above. Either way it doesn't prove that multi-field sort works.
  Fix: correct the expected order, and add a case with no spaces and one with a descending field such as `-number`.

- **[Warning]** `packages/graphql/src/schema/fieldToSchemaMap.ts:419-460`: the join field's `sort` argument is also a `GraphQLString`, and it is still passed through unsplit. A comma-separated sort works on collection queries but not on join fields. This is part of the same pattern.
  Fix: apply the same shared split/trim helper to `sort` here.

- **[Nit]** `packages/graphql/src/resolvers/collections/find.ts:32-37` (and the same lines in `findVersions.ts`): the diff reformats the `req` and `select` lines, and `globals/findVersions.ts` gets a trailing-comma change as well. None of that relates to the feature and it makes the diff noisier.
  Fix: drop the reformatting, or move it to a separate commit.

VERDICT: REQUEST CHANGES

---

## PR 8, run 1

[Pull request #8](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/8): Pass serverURL through to all admin URL helpers. Model: claude-opus-5-5.

I found four problems that block this PR and one smaller one.

## Summary
The PR passes `config.serverURL` into almost every `formatAdminURL` call in `packages/next` and `packages/ui`. It also adds `formatApiURL` (`packages/payload/src/utilities/formatApiURL.ts`), a thin wrapper around `formatAdminURL`, and uses it for client API fetches and form actions.

That works for links and fetches, which go to the browser or `fetch`. It breaks anywhere the formatted value is compared with a request path, or is later given another prefix. `formatAdminURL` returns an absolute URL once `serverURL` is set (`packages/payload/src/utilities/formatAdminURL.ts:20`), but the router, the public-route check, custom-view lookup, safe-redirect and the local request builder all expect a path starting with `/`.

The PR does not move a money number or change who can read or write what, so the policy's blast-radius list does not apply.

## Findings
- **[Blocker]** `packages/next/src/views/Root/index.tsx:66-70`: [general/wrong-result] `currentRoute` now includes `serverURL`. Take `serverURL = https://host` and `adminRoute = /admin`: on `/admin/login`, `currentRoute` becomes `https://host/admin/login`. Several places then go wrong:
  - `isPublicAdminRoute` (line 147) calls `getRouteWithoutAdmin`, which gives `https://host/login`. That does not start with `/login`, so the login, forgot, reset and create-first-user pages are no longer treated as public. A logged-out user is sent from login back to login, over and over.
  - `getRouteData.ts:143` checks `currentRoute === adminRoute`, which is never true now, so the dashboard no longer matches.
  - `getCustomViewByRoute.ts:27-35` strips `adminRoute` and matches the rest against custom view paths like `/my-view`. None of them match any more.
  - `handleAuthRedirect` puts the absolute `currentRoute` into `?redirect=`. `getSafeRedirect` refuses anything that does not start with `/`, so the user loses their redirect target after login.
  - `urlSuffix` (line 141) is passed to `createLocalReq.ts:43`, which builds `${serverURL}${urlSuffix}`. That produces `https://hosthttps://host/admin/...` as `req.url`.

  This happens with any configured `serverURL`, which is exactly the setup the PR is meant to fix.
  Fix: keep `currentRoute` as a path (drop `serverURL` here, and in `createFirstUserRoute` at line 222 and in `getRouteData.ts:163`). Add `serverURL` only to values that become `href`s or `redirect()` targets.
- **[Blocker]** `packages/next/src/views/Versions/index.tsx:118-122`: [general/broken-query] The global branch dropped the `/globals` segment. It used to call `${apiRoute}/globals/${globalSlug}/versions`; now it calls `${apiRoute}/${globalSlug}/versions`. Because that route doesn't exist, the versions list view for every global fetches a missing route and fails.
  Fix: `path: collectionSlug ? `/${collectionSlug}/versions` : `/globals/${globalSlug}/versions``.
- **[Blocker]** `packages/next/src/views/NotFound/index.tsx:68`: [general/wrong-result] `urlSuffix` now includes `serverURL`. `createLocalReq.ts:43` adds `serverURL` in front again, so the request URL is malformed (`https://hosthttps://host/admin/not-found`). This is the same pattern as the Root `urlSuffix` above.
  Fix: build `urlSuffix` without `serverURL`.
- **[Blocker]** `packages/ui/src/graphics/Account/index.tsx:25`: [general/wrong-result] `usePathname()` returns a path such as `/admin/account`. The code compares it with an absolute URL (`https://host/admin/account`), so `isOnAccountPage` is never true when `serverURL` is set, and the account icon never shows as active.
  Fix: leave `serverURL` out of this comparison.
- **[Warning]** `packages/next/src/views/Account/ResetPreferences/index.tsx:38-42`: this call passes `serverURL: undefined`, the only API call in the PR to do so. It contradicts the PR's goal, and the preferences reset still ignores the configured `serverURL`.
  Fix: read `serverURL` from `useConfig()` and pass it.

VERDICT: REQUEST CHANGES

---

## PR 8, run 2

[Pull request #8](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/8): Pass serverURL through to all admin URL helpers. Model: claude-opus-5-5.

## Summary

The PR passes `serverURL` to almost every `formatAdminURL` call in `packages/next` and `packages/ui`. It also adds `formatApiURL` (`packages/payload/src/utilities/formatApiURL.ts`), which is a thin wrapper around `formatAdminURL` and is exported from `payload/shared`. Hand-built API URLs (`${serverURL}${apiRoute}/...`) are switched over to it.

Two problems with the approach:

1. **`serverURL` is a full origin like `https://cms.example.com`, not a path prefix.** Once it is passed in, `formatAdminURL` returns an absolute URL. Much of the changed code then compares that result to a path: the route segments, `usePathname()`, `adminRoute`, or a `startsWith(segment)` check. So whenever `serverURL` is configured, routing, the public-route checks and the "active" UI state all break.
2. **It doesn't address the stated goal.** `formatAdminURL` already has a separate `basePath` argument, and the PR never passes it. Putting the origin in front of a URL does not add a basePath.

Blast radius: no money numbers change. Access does change. The Root page's public-route gate (`isPublicAdminRoute` / `isCustomAdminView`) and `handleAuthRedirect` now get an absolute `currentRoute`. Affected callers: `views/Root/index.tsx:147-155`, `getRouteData.ts:143,161-163,176,428`, `getCustomViewByRoute.ts:27-28`, `isPublicAdminRoute.ts:31`, `isCustomAdminView.ts:19`, `handleAuthRedirect.ts:26-31`.

## Findings

- **[Blocker]** `packages/next/src/views/Root/index.tsx:66`: [general/wrong-result] `currentRoute` is now `https://host/admin/...`, but the code that reads it expects a path.
  - `getRouteData.ts:143` checks `currentRoute === adminRoute`, which is never true, so the dashboard at `/admin` no longer resolves.
  - `isPublicAdminRoute.ts:31-33` strips `adminRoute` and leaves `https://host/login`. That never `startsWith('/login')`, so the login, forgot-password and reset pages count as non-public. A visitor who is not logged in is redirected to login again and again.
  - `getCustomViewByRoute.ts:27-28` and `isCustomAdminView.ts:19` leave the origin in place, so custom views never match.
  - `handleAuthRedirect.ts:26` now sets `redirect=` to an absolute URL even for the dashboard, because `route !== adminRoute` is always true.
  - `createFirstUserRoute` (line 222) has the same problem, though it still compares equal to `currentRoute`.

  This breaks the whole admin for any setup that sets `serverURL`, which is a common setting (for example `test/payload-cloud/config.ts:35`).
  Fix: keep `currentRoute`, `createFirstUserRoute` and the matcher path in `getRouteData.ts:163` relative (drop `serverURL`). Add the origin only when building a URL for an external link or a fetch.

- **[Blocker]** `packages/next/src/elements/Nav/index.client.tsx:37-66`: [general/wrong-result] `usePathname()` returns a path only, while `folderURL` and `href` are now absolute. So `pathname.startsWith(href)` is always false: no nav item shows as active, and `BrowseByFolderButton` is never active.
  The same pattern appears in:
  - `packages/next/src/elements/DocumentHeader/Tabs/Tab/TabLink.tsx:36-57`: `isActive` compares `pathname` with `docPath`/`href`, so the current document tab is never disabled or highlighted.
  - `packages/ui/src/graphics/Account/index.tsx:25`: `isOnAccountPage` is always false.

  Fix: don't pass `serverURL` where the result is compared with `pathname`. Alternatively, compare a relative URL and build the absolute one only for `href`.

- **[Warning]** `packages/next/src/views/Account/ResetPreferences/index.tsx:42`: `formatApiURL` is called with `serverURL: undefined`. That contradicts the PR's goal: this call is the same as before, while every other API call now uses the configured `serverURL`. The required parameter is filled with a placeholder.
  Fix: pass `config.serverURL` from `useConfig()`, the same way the other call sites do.

- **[Warning]** `packages/payload/src/utilities/formatApiURL.ts:6-17`: The PR says the goal is basePath support, but neither helper gets `basePath` at any changed call site. Routing API calls through `formatAdminURL` also inherits its special handling of `adminRoute === '/'`: with `routes.api: '/'` and an empty path, it returns `/` instead of the old string concatenation. That edge case is fine today, but it ties API URL behaviour to admin-route rules.
  Fix: if basePath is the goal, read it from the Next config and pass `basePath`. Give `formatApiURL` its own small implementation rather than reusing the admin one.

- **[Warning]** `packages/ui/src/views/Edit/index.tsx` (`apiURL`): before, `apiURL` was `''` when there was neither a collection nor a global slug. Now it is `${serverURL}${apiRoute}`, a non-empty string, so code that checks whether `apiURL` is empty or truthy now sees the bare API root.
  Fix: keep the `''` result when neither slug is set.

- **[Nit]** `packages/next/src/views/Versions/index.tsx:120`: the global branch changed from `/globals/${globalSlug}/versions` to `/${globalSlug}/versions`, which drops the `/globals` segment. `fetchURL` is currently declared but never read in `Versions/index.client.tsx:18`, so nothing breaks today. It would point to the wrong endpoint the moment it is used.
  Fix: restore `/globals/${globalSlug}/versions`, or remove the unused prop.

VERDICT: REQUEST CHANGES

---

## PR 9, run 1

[Pull request #9](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/9): Upload files to cloud storage after validation instead of before. Model: claude-sonnet-5-5.

## Summary

This PR moves the cloud-storage upload from a `beforeChange` hook to an `afterChange` hook (`packages/plugin-cloud-storage/src/hooks/afterChange.ts`). The goal is that invalid documents no longer leave orphaned files in the bucket. It also adds a `restricted-media` test collection and two S3 integration tests.

The problem is that adapters write back into `data` during `handleUpload`, and that only works in `beforeChange`. Moving the hook to `afterChange` means those writes no longer reach the database. The PR did not look at this.

Blast radius is not required, because this change involves no money numbers or access control.

## Findings

- **[Blocker]** `packages/plugin-cloud-storage/src/hooks/afterChange.ts:50` `[general/data-loss]`: `handleUpload` is now called with `data: doc`, which is the already-persisted document. Adapters set metadata on `data` and rely on it being saved.
  - `packages/storage-uploadthing/src/handleUpload.ts:41-45` sets `data._key` and `data.sizes[x]._key`, and also overwrites `data.filename`.
  - `packages/storage-vercel-blob/src/handleUpload.ts:34` rewrites `data.filename` to the name with a random suffix.
  - In `afterChange` these writes change only the in-memory doc. The database keeps the old filename and has no `_key`.
  - The stored document then points to a file name that does not exist in the bucket. For uploadthing, the key needed for deletion is lost, so `afterDelete` cannot remove the file.
  - Any adapter or user hook that mutates `data` has the same problem.
  - Fix: keep the mutation-capable upload step in `beforeChange`. Alternatively, after `handleUpload` in `afterChange`, persist the mutated fields with a follow-up `req.payload.update` or a direct DB update that passes `req`. Neither approach is simple, so I would first consider validating before the upload through a hook that runs later in the `beforeChange` order.

- **[Blocker]** `packages/plugin-cloud-storage/src/hooks/afterChange.ts:23-45` `[general/data-loss]`: on update, the old files are deleted from the bucket and the new ones uploaded only after the DB write has committed. If `handleUpload` throws, the old files are already gone and the DB row has already been updated. The failure also leaves an inconsistent state. A rollback happens only where the adapter supports transactions, which is not the case for standalone Mongo or SQLite without transactions. Before this change, a failure aborted before the write.
  - Fix: upload the new files first, then delete the old ones. Otherwise handle the rollback explicitly.

- **[Warning]** `packages/plugin-cloud-storage/src/hooks/afterChange.ts:64`: the error handler logs `doc.filename`. For adapters that rename the file this may not match the uploaded name. Also, `return doc` discards nothing, but it implies that mutations are saved, which is misleading.
  - Fix: add a comment, or return nothing.

- **[Warning]** `test/plugin-cloud-storage/int.spec.ts:107-148`: the new tests run only against S3, using `client`, `TEST_BUCKET` and `HeadObjectCommand`. The config also enables `restrictedMediaSlug` for azure and gcs. The tests do not cover the uploadthing or vercel-blob mutation case from the first finding, and an adapter-written filename change would not have been caught.
  - Fix: add a test that checks the persisted `filename` after an upload where the adapter renames the file.

- **[Nit]** `test/plugin-cloud-storage/test.json:1-14`: the fixture contains person-like names and e-mail addresses. Use obviously fake placeholder values, or a minimal `{}`.

- **[Nit]** `tsconfig.base.json:98`: the diff removes the trailing newline, which looks like an accidental, unrelated change. Restore it.

- **[Nit]** `test/plugin-cloud-storage/config.ts:14`: the import order is not alphabetical (`restrictedMediaSlug` before `prefix`). Sort it to match the lint rule.

VERDICT: REQUEST CHANGES

---

## PR 9, run 2

[Pull request #9](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/9): Upload files to cloud storage after validation instead of before. Model: claude-sonnet-5-5.

## Summary

The PR moves the cloud-storage upload from a `beforeChange` hook to an `afterChange` hook (`packages/plugin-cloud-storage/src/hooks/afterChange.ts`). Files are then sent only after field validation passes. It adds a `restricted-media` test collection and two S3 integration tests. It also drops the trailing newline in `tsconfig.base.json`.

I found one regression. Several storage adapters change `data` during `handleUpload` and rely on the hook's return value being saved. An `afterChange` hook runs after the write, so those changes are now lost.

Blast radius: this change doesn't touch money numbers or access control, so REVIEW.md doesn't ask for a list. The affected callers are the `handleUpload` implementations in the repo that modify `data`:
- `packages/storage-uploadthing/src/handleUpload.ts:42-45`
- `packages/storage-vercel-blob/src/handleUpload.ts:34`

## Findings

- **[Blocker]** `packages/plugin-cloud-storage/src/hooks/afterChange.ts:50` `[general/data-loss]`: `handleUpload` now gets `doc`, which is already saved, instead of the pre-save `data`. Two adapters write to that object and relied on `beforeChange` persisting it:
  - uploadthing sets `data._key`, `data.sizes[x]._key` and `data.filename` (`storage-uploadthing/src/handleUpload.ts:42-45`).
  - vercel-blob rewrites `data.filename` from the returned URL (`storage-vercel-blob/src/handleUpload.ts:34`).

  Those changes now go only to the in-memory `doc`. The database keeps the original filename and has no `_key`. Later reads, URL generation and deletes (which look up by key or filename) then point at the wrong or a missing object.
  The hook's `return doc` doesn't help, because `afterChange` runs after the write and nothing writes the result back.
  Fix: either perform the upload in a step whose changes get saved, such as `beforeChange` after validation, or a hook that runs after validation but before the write. Or have `afterChange` explicitly update the document with the adapter-modified fields (`_key`, `filename`, `sizes`), without re-running the upload hooks. Add integration tests for uploadthing and vercel-blob that check the stored `filename` and `_key`.

- **[Warning]** `packages/plugin-cloud-storage/src/hooks/afterChange.ts:21-45`: The old files are deleted in `afterChange`, and the new uploads happen after that. If an upload fails, the hook throws. With a transactional database the new document row rolls back, but the old files are already gone from storage. The old document still exists and now points at deleted objects. A later `afterChange` hook that throws leaves the same mismatch, and also leaves the new files uploaded.
  Fix: upload the new files first and delete the old ones only after every upload has succeeded. Consider deleting in a separate `afterCommit` step.

- **[Warning]** `test/plugin-cloud-storage/int.spec.ts:107-148`: The new tests only run for S3, and only check that the object count stays the same or that one object exists. They don't cover the adapters that modify `data`, which is where the regression above occurs. The first test also counts bucket objects, so it can be flaky if other tests run in parallel against the same bucket.
  Fix: also assert on the stored document (`filename`, `_key`) and cover the other adapters.

- **[Nit]** `tsconfig.base.json:98`: The change only removes the trailing newline and has nothing to do with this PR.
  Fix: revert this file.

- **[Nit]** `test/plugin-cloud-storage/test.json:1`: This fixture holds fake person names and e-mail addresses, and its name suggests it's a general file. It's only used as a non-PNG file for the rejection test.
  Fix: replace it with neutral content, such as `{"a":1}`, and give it a clearer name.

VERDICT: REQUEST CHANGES

---

## PR 10, run 1

[Pull request #10](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/10): Respect collection generateFileURL when storing file URLs. Model: claude-sonnet-5-5.

## Summary

The PR makes `beforeChange` and `afterRead` prefer the collection's `generateFileURL` and fall back to `adapter.generateURL`. It also passes `generateFileURL` into `getBeforeChangeHook` from `getFields.ts`, for both the main URL field and the size URL fields. A new int test and a `media-with-custom-url` fixture collection cover the custom-URL case.

Blast-radius lists aren't needed: no money numbers or access rules change.

Two things regress in the hooks themselves:
- `beforeChange` no longer skips the write when there is no filename.
- `afterRead` no longer applies `generateFileURL` when `disablePayloadAccessControl` is false.

## Findings

- **[Blocker]** `packages/plugin-cloud-storage/src/hooks/beforeChange.ts:25` `[general/wrong-result]`: The PR removes the `if (!filename) return value` guard. `filename` is now `newFilename || originalFilename`, and it is `undefined` in these cases: (a) a size entry that doesn't exist, for example an image smaller than the size's target or a non-image upload; (b) a create or update with no file. The hook then still runs `generateFileURL` or `adapter.generateURL` with `filename: undefined`, and the result is stored in the DB.
  - The S3 adapter's `generateURL` (`packages/storage-s3/src/generateURL.ts`) does `encodeURIComponent(filename)`. That gives `.../bucket/prefix/undefined`, so every size without a file gets a bogus URL, and an update with no file does the same.
  - The new test fixture's `generateFileURL` returns `null` for an empty filename. That shows the author knew the hook can be called without one, yet this hook now overwrites the existing `value` with `null`.
  - Fix: restore `if (!filename) return value` after computing `filename`, before any URL generation.

- **[Blocker]** `packages/plugin-cloud-storage/src/hooks/afterRead.ts:20` `[general/wrong-result]`: Before this PR, `generateFileURL` ran in `afterRead` whenever it was set, regardless of `disablePayloadAccessControl`. Now it runs only inside `if (disablePayloadAccessControl && filename)`.
  - Collections with a custom `generateFileURL` and the default access control (`disablePayloadAccessControl` false or unset) silently stop getting their custom URLs on read. The PR description doesn't mention this, and it contradicts the stated "prefer generateFileURL".
  - Fix: apply `generateFileURL` outside the `disablePayloadAccessControl` condition, as before, and use the `disablePayloadAccessControl` branch only for the adapter fallback. Then add a test for the access-control-enabled case.

- **[Warning]** `packages/plugin-cloud-storage/src/hooks/beforeChange.ts:17`: The `else` after an early `return` adds a nesting level and drops the explanatory comment about the `disablePayloadAccessControl: true` / core-hook split. Fix: restore the early return with the comment and flatten the body.

- **[Nit]** `test/plugin-cloud-storage/config.ts:96`: The `as S3StorageOptions[...]` cast hides a type mismatch. Fix: type the entry properly instead of casting.

VERDICT: REQUEST CHANGES

---

## PR 10, run 2

[Pull request #10](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/10): Respect collection generateFileURL when storing file URLs. Model: claude-sonnet-5-5.

## Summary
This PR makes the cloud-storage `beforeChange` hook and the `afterRead` hook prefer a collection's `generateFileURL` and fall back to `adapter.generateURL`. `getFields.ts` now passes `generateFileURL` to the `beforeChange` hook for the main URL field and for the size fields. A new test collection and an integration test cover the custom URL case.

No money numbers or org-access checks are touched, so no blast-radius list is needed. The changed hooks are used only through `getFields`, in `packages/plugin-cloud-storage/src/fields/getFields.ts:74-151`.

## Findings
- **[Blocker]** `packages/plugin-cloud-storage/src/hooks/beforeChange.ts:25-44` `[general/wrong-result]`: The PR removes the `if (!filename) return value` guard, so the hook now calls `generateFileURL` or `adapter.generateURL` even when no filename exists. With `disablePayloadAccessControl: true`, this happens in two cases:
  - A size variant that was not generated, such as an image smaller than that size. `data.sizes[size.name].filename` is then undefined, and the stored size URL becomes a bogus value such as `.../undefined`.
  - A non-upload update where `data` has no file.

  Before this PR, the stored value was left unchanged in these cases. That "undefined in URLs" problem is the one the new test comment says the PR fixes. Only the test's `generateFileURL` handles a missing filename, by returning null. Adapter `generateURL` implementations and user-supplied `generateFileURL` functions generally do not.
  Fix: restore `if (!filename) return value` after the filename is computed, before either generator is called.

- **[Warning]** `packages/plugin-cloud-storage/src/hooks/beforeChange.ts:21-23`: The filename now falls back to `originalDoc`, but `prefix` still comes only from `data?.prefix`. On an update where `data` has no `prefix`, the stored URL is built with the old filename and no prefix, so it points to the wrong object. `afterRead.ts` takes its prefix from the stored doc.
  Fix: use `const prefix = data?.prefix ?? originalDoc?.prefix`.

- **[Warning]** `packages/plugin-cloud-storage/src/hooks/afterRead.ts:20-36`: `generateFileURL` is now applied only when `disablePayloadAccessControl && filename`. Before the PR, it ran whenever it was set, on every read, and even without a filename. Collections that set `generateFileURL` without `disablePayloadAccessControl` now silently get Payload's default URL on read. That is a behaviour change the PR description does not mention.
  Fix: if this is intended, say so in the description and add a test. Otherwise keep the old unconditional `generateFileURL` branch.

- **[Nit]** `packages/plugin-cloud-storage/src/hooks/beforeChange.ts:20-45`: The `if (!disablePayloadAccessControl) { return value } else { ... }` form nests the whole hook body in `else`, and the explanatory comment about the "core beforeChange hook" was deleted.
  Fix: use an early return with no `else`, and keep the comment.

- **[Nit]** `test/plugin-cloud-storage/config.ts:96`: The `as S3StorageOptions[...]` cast hides a type mismatch.
  Fix: type the option properly, or comment why the cast is needed.

VERDICT: REQUEST CHANGES
