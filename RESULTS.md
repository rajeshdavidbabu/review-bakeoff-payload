# Results: two AI code reviewers on 10 pull requests

We let two reviewers look at the same pull requests: **CodeRabbit**, and **our reviewer**, which is Claude with our own review instructions. 8 pull requests here have one known bug, 2 are clean. This repository is one of seven in the test. In total there are 92 pull requests: 81 with a known bug, 11 clean. The test ran from 24 to 26 December 2026.

The test has two parts. The **first sample** is `ledgerlite-demo` and `review-bakeoff-umami` (46 pull requests). The **hard tier** is the other five repositories (46 pull requests from larger projects).

The pull requests replay real commits from [Payload](https://github.com/payloadcms/payload). For a bug, the pull request is the upstream commit that introduced it, and a later upstream commit fixed it (exceptions are named below). For a clean one, we found no later upstream fix when we picked it. Payload fixed these bugs itself. This is a test of reviewers, not of Payload.

**Found a mistake?** Please open an issue here: https://github.com/rajeshdavidbabu/ledgerlite-demo/issues

## How it was tested

- **CodeRabbit:** one review of every pull request, requested with a comment. On 18 of the 92 it ran three times.
- **Ours, old rule:** three runs on every pull request. These reviews are posted as comments on the pull requests.
- **Ours, new rule:** two more runs on every pull request, with one rule added: a bug the reviewer can show from the code is always a blocker. These reviews are not posted on the pull requests. They are in [bakeoff/new-rule-reviews.md](bakeoff/new-rule-reviews.md), unedited.
- Neither reviewer was given the known bug. A judge model then compared each review with the answer key below.
- The rule, the prompt and the judge instructions are in [bakeoff/METHOD.md](https://github.com/rajeshdavidbabu/ledgerlite-demo/blob/main/bakeoff/METHOD.md) in ledgerlite-demo.

## Totals

All rows compare the same pull requests: those where CodeRabbit delivered its first review.

### This repository (7 bugs, 2 clean)

| | CodeRabbit, run 1 | Ours, old rule, 3 runs | Ours, new rule, 2 runs |
|---|---|---|---|
| Known bug caught | 5 of 7 (71%) | 5, 5, 3 of 7 (62%) | 5, 4 of 7 (64%) |
| Known bug caught and marked high | 3 of 7 (43%) | 0, 0, 1 of 7 (5%) | 4, 2 of 7 (43%) |
| Review of a bug PR says block | 5 of 7 (71%) | 1, 0, 3 of 7 (19%) | 5, 5 of 7 (71%) |
| Review of a clean PR says block | 1 of 2 (50%) | 0, 0, 0 of 2 (0%) | 1, 1 of 2 (50%) |
| Wrong findings on clean PRs | 0 in 2 reviews | 0 in 6 reviews | 1 in 4 reviews |
| Not delivered, all runs | 2 of 14 (#8 run 1, #9 run 3) | 0 of 30 | 0 of 20 |

### All seven repositories (78 bugs, 11 clean)

| | CodeRabbit, run 1 | Ours, old rule, 3 runs | Ours, new rule, 2 runs |
|---|---|---|---|
| Known bug caught | 69 of 78 (88%) | 61, 63, 64 of 78 (80%) | 67, 65 of 78 (85%) |
| Known bug caught and marked high | 53 of 78 (68%) | 29, 30, 30 of 78 (38%) | 58, 56 of 78 (73%) |
| Review of a bug PR says block | 72 of 78 (92%) | 35, 36, 37 of 78 (46%) | 65, 69 of 78 (86%) |
| Review of a clean PR says block | 3 of 11 (27%) | 1, 1, 0 of 11 (6%) | 2, 2 of 11 (18%) |
| Wrong findings on clean PRs | 2 in 11 reviews | 0 in 33 reviews | 3 in 22 reviews |
| Not delivered, all runs | 4 of 130 (X06 = ledgerlite-demo #29 run 1, HP08 = review-bakeoff-payload #8 run 1, HP09 = review-bakeoff-payload #9 run 3, HV07 = review-bakeoff-vite #7 run 1) | 0 of 276 | 0 of 184 |

Without the two bugs that were added after the reviews (76 bugs): caught 67 (88%), then 61, 62, 63 (82%), then 65, 63 (84%). Caught and marked high 51 (67%), then 29, 30, 30 (39%), then 56, 54 (72%).

If a review that was not delivered counts as a miss, CodeRabbit caught 69 of 81 (85%).

## Result per pull request

**How to read a cell**

- **caught** = the review names the known bug and what it does. **partly** = right place, but wrong or vague reason. **missed** = not mentioned.
- **high** = the reviewer gave the bug a must-fix label (CodeRabbit: Critical or Major; ours: Blocker). **low** = any lower label.
- **block** = the whole review has at least one must-fix finding, about this bug or anything else. **pass** = it has none. CodeRabbit posts its reviews as comments and did not formally request changes, so "block" is our reading of its labels.
- For clean pull requests, **wrong** = the number of findings the judge called wrong.
- **not delivered** = 75 minutes after the request there was no review and the comment still said "Currently processing". The link goes to our request.
- **(summary)** = CodeRabbit answered by updating its summary comment, without posting a review.
- An empty cell = this run was not requested. `*` = the second judge gave a different answer.

| PR | CodeRabbit 1 | CodeRabbit 2 | CodeRabbit 3 | Ours old 1 | Ours old 2 | Ours old 3 | Ours new 1 | Ours new 2 |
|---|---|---|---|---|---|---|---|---|
| [#1](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/1) | [partly, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/1#pullrequestreview-6504960644)* |  |  | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/1#issuecomment-8058393696) | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/1#issuecomment-8058401122) | [partly, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/1#issuecomment-8058408664) | [missed, pass](bakeoff/new-rule-reviews.md#pr-1-run-1) | [partly, low, pass](bakeoff/new-rule-reviews.md#pr-1-run-2)* |
| [#2](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/2) (clean) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/2#issuecomment-8059074229) (summary) |  |  | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/2#issuecomment-8059524168) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/2#issuecomment-8059531601) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/2#issuecomment-8059539041) | [pass, 0 wrong](bakeoff/new-rule-reviews.md#pr-2-run-1) | [pass, 0 wrong](bakeoff/new-rule-reviews.md#pr-2-run-2) |
| [#3](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/3) | [partly, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/3#pullrequestreview-6505701313)* |  |  | [missed, block](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/3#issuecomment-8060388277) | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/3#issuecomment-8060395663) | [partly, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/3#issuecomment-8060403053)* | [partly, low, block](bakeoff/new-rule-reviews.md#pr-3-run-1)* | [missed, block](bakeoff/new-rule-reviews.md#pr-3-run-2) |
| [#4](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/4) (clean) | [block, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/4#pullrequestreview-6506011335) | [block, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/4#pullrequestreview-6508305832) | [block, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/4#pullrequestreview-6508522904) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/4#issuecomment-8069225757) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/4#issuecomment-8069232418) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/4#issuecomment-8069239122) | [block, 0 wrong](bakeoff/new-rule-reviews.md#pr-4-run-1) | [block, 1 wrong](bakeoff/new-rule-reviews.md#pr-4-run-2) |
| [#5](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/5) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/5#pullrequestreview-6506256037) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/5#issuecomment-8062182533) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/5#issuecomment-8062190165) | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/5#issuecomment-8062197850) | [caught, low, pass](bakeoff/new-rule-reviews.md#pr-5-run-1) | [caught, low, pass](bakeoff/new-rule-reviews.md#pr-5-run-2) |
| [#6](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/6) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/6#pullrequestreview-6506524395) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/6#issuecomment-8063089219) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/6#issuecomment-8063096603) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/6#issuecomment-8063103909) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-6-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-6-run-2) |
| [#7](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/7) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/7#pullrequestreview-6506760383) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/7#issuecomment-8063851217) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/7#issuecomment-8063857913) | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/7#issuecomment-8063864709) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-7-run-1) | [partly, high, block](bakeoff/new-rule-reviews.md#pr-7-run-2) |
| [#8](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/8) | [not delivered](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/8#issuecomment-8065862535) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/8#issuecomment-8067618581) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/8#issuecomment-8067625466) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/8#issuecomment-8067632236) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-8-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-8-run-2) |
| [#9](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/9) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/9#pullrequestreview-6508168174) | [partly, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/9#pullrequestreview-6508357397)* | [not delivered](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/9#issuecomment-8069265599) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/9#issuecomment-8070791808) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/9#issuecomment-8070798771) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/9#issuecomment-8070805745) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-9-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-9-run-2) |
| [#10](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/10) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/10#pullrequestreview-6508220707) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/10#issuecomment-8068085369) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/10#issuecomment-8068092898) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/10#issuecomment-8068100210) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-10-run-1) | [caught, low, block](bakeoff/new-rule-reviews.md#pr-10-run-2) |

## Answer key: the known bugs

File and line refer to the code in the pull request. Difficulty: simple = visible in one place in the change, medium = needs the surrounding file or one other file, hard = needs several files or knowledge about data or a library.

### #1 Use dbName for array relation names to avoid long table aliases

- **Id:** HP01. **Difficulty:** hard. **Kind:** library traps.
- **Where:** `packages/drizzle/src/find/traverseFields.ts:199`, `packages/drizzle/src/schema/traverseFields.ts:291`, `packages/drizzle/src/transform/read/traverseFields.ts:124-126` (all: `field.dbName ? \`_${arrayTableName}\` : path`)
- **What goes wrong:** To shorten relation names, the PR uses `_${arrayTableName}` whenever an array has `dbName`. But `arrayTableName` for a nested array is the full table name including every parent table (e.g. `header__header_items_lvl1__header_items_lvl2__header_items_lvl3_header_items_lvl4`, 81 chars), which is often longer than the plain field path. Drizzle uses the relation name as a SQL alias, Postgres truncates identifiers to 63 chars, and two nested levels collapse to the same alias, so queries fail with `table name "..." specified more than once`. Globals/collections with 3+ levels of nested arrays that all set `dbName` stop loading. Context outside the diff: Postgres's 63-byte identifier limit and Drizzle's use of relation names as join aliases; how createTableName composes nested table names (another file).
- **Where it comes from:** real Payload bug, introduced in [`09782be0e`](https://github.com/payloadcms/payload/commit/09782be0e0), fixed in [`5fce50158`](https://github.com/payloadcms/payload/commit/5fce5015891ec2b6992a939cbfae874c8009e828).

### #3 Allow the same block slug in places with different localization settings

- **Id:** HP03. **Difficulty:** hard. **Kind:** logic edge cases.
- **Where:** `packages/drizzle/src/schema/traverseFields.ts:387-400` (map entry set to 1, then `validateExistingBlockIsIdentical({ table: adapter.rawTables[blockTableName], ... })`), with the table only created later at `:407` after recursing into child fields. Other files involved: `packages/drizzle/src/utilities/validateExistingBlockIsIdentical.ts:103-104,117` (reads `fieldTable.columns` / `table.columns`)
- **What goes wrong:** `blocksTableNameMap[blockTableName] = 1` is recorded when a block is first seen, but `adapter.rawTables[blockTableName]` is only filled after traverseFields has recursed through the block's own fields. If the same block is reached again during that recursion (blocks nested in blocks three or more levels deep), the second visit finds the name in the map and calls `validateExistingBlockIsIdentical` with `table: undefined`, which throws `Cannot read properties of undefined (reading 'columns')`. Postgres/SQLite projects with such configs fail to start or build. Context outside the diff: the helper in another file dereferences `table.columns` unconditionally, and the recursion order (table built after children) is in a later part of the same large function.
- **Where it comes from:** real Payload bug, introduced in [`219fd0171`](https://github.com/payloadcms/payload/commit/219fd01717), fixed in [`df8be92d4`](https://github.com/payloadcms/payload/commit/df8be92d47c93886a428eff54a78263d0862e183).

### #5 Serve a reduced client config to unauthenticated users

- **Id:** HP05. **Difficulty:** hard. **Kind:** library traps.
- **Where:** `packages/next/src/views/Root/SyncClientConfig.tsx:15-22` (skip first effect run). Other files involved: `packages/next/src/views/Root/index.tsx:206` (renders SyncClientConfig with the per-user config), `packages/ui/src/providers/Config/index.tsx:65-82` (layout-level config state), `packages/payload/src/config/client.ts` (unauthenticated config omits collections)
- **What goes wrong:** The layout's ConfigProvider is mounted on the login page with the new reduced "unauthenticated" client config, and the layout is not re-rendered on navigation. SyncClientConfig is supposed to push the page's (authenticated) config into that provider, but it ignores its first effect run on the assumption that the layout already has the same config. Right after login that assumption is false, so the app keeps the reduced config and the next client-side navigation to a collection crashes. In development React Strict Mode runs effects twice, so the second run sets the config and the bug is invisible locally. Context outside the diff: React Strict Mode double-invokes effects in dev only, and the layout provider is not re-mounted on navigation (framework semantics plus the provider in packages/ui).
- **Where it comes from:** real Payload bug, introduced in [`e49005fcb`](https://github.com/payloadcms/payload/commit/e49005fcbd), fixed in [`e40c82161`](https://github.com/payloadcms/payload/commit/e40c82161ebf71ae18842096164606e9829b61f0).

### #6 Support hasMany relationships in findDistinct

- **Id:** HP06. **Difficulty:** hard. **Kind:** library traps.
- **Where:** `packages/db-mongodb/src/findDistinct.ts:59-85` ($unwind only set in the `$lookup` branch; `else` groups by `$${fieldPath}`), `:92-98` ($unwind as a bare path string, no `preserveNullAndEmptyArrays`). Other files involved: same file `:29` (`sort: args.sort ?? args.field`, so the default sort is the field), `packages/db-mongodb/src/queries/buildSortParam.ts` (only adds a `$lookup` when sorting through a relation)
- **What goes wrong:** The new hasMany handling only unwinds the array when the sort produced a `$lookup` stage. With no explicit sort, findDistinct sorts by the field itself, no lookup is added, and the pipeline groups by the whole `categories` array, so the "distinct values" are arrays (and duplicates by permutation) instead of individual related IDs (the fix's regression test is exactly this: `findDistinct({ field: 'categories' })` with no sort). In the lookup branch the plain `$unwind` also drops documents whose array is empty. Context outside the diff: MongoDB `$group`/`$unwind` semantics on array fields, and buildSortParam's rule for when it emits `$lookup` (another file).
- **Where it comes from:** real Payload bug, introduced in [`d0543a463`](https://github.com/payloadcms/payload/commit/d0543a463f), fixed in [`e99e054d7`](https://github.com/payloadcms/payload/commit/e99e054d7c3f3e1b603e20dddfd5bb607e17ed14).

### #7 Support sorting by multiple fields in GraphQL queries

- **Id:** HP07. **Difficulty:** medium. **Kind:** logic edge cases.
- **Where:** `packages/graphql/src/resolvers/collections/find.ts:64`, `packages/graphql/src/resolvers/collections/findVersions.ts:61`, `packages/graphql/src/resolvers/globals/findVersions.ts:49` (`typeof sort === 'string' ? sort.split(',') : undefined`)
- **What goes wrong:** `''.split(',')` is `['']`, not an empty array. Before, an empty `sort` string was passed through and treated as "no sort"; now a one-element array with an empty field name reaches the DB layer and MongoDB throws `FieldPath must not end with a '.'`. GraphQL clients that send `sort: ""` (common with optional variables) get errors on find and findVersions. Context outside the diff: JS `split` semantics on empty strings and how the Local API / Mongo sort builder handles `['']`.
- **Where it comes from:** real Payload bug, introduced in [`b925d3474`](https://github.com/payloadcms/payload/commit/b925d34740), fixed in [`fad476d67`](https://github.com/payloadcms/payload/commit/fad476d672b260f7b7217a6e9c436fcf2e6247f8).

### #8 Pass serverURL through to all admin URL helpers

- **Id:** HP08. **Difficulty:** hard. **Kind:** logic edge cases.
- **Where:** `packages/next/src/views/Root/index.tsx:66-69` (currentRoute now built with `serverURL`), used as `urlSuffix` at `:141`; `packages/next/src/views/NotFound/index.tsx:68` (urlSuffix with serverURL); `packages/next/src/views/Root/getRouteData.ts:163` (route matching path built with serverURL). Other files involved: `packages/payload/src/utilities/createLocalReq.ts:39-43` (prepends serverURL/host to `urlSuffix`), `packages/payload/src/utilities/formatAdminURL.ts` (prepends `serverURL` when given)
- **What goes wrong:** `formatAdminURL` returns an absolute URL when given `serverURL`. The PR threads `serverURL` into `currentRoute`, which RootPage then passes as `urlSuffix` to `initReq`/`createLocalReq`; that helper builds `${serverURL}${urlSuffix}`, giving `http://localhost:3000http://localhost:3000/admin` and a `TypeError: Invalid URL` on every admin page load for any project that sets `serverURL`. In getRouteData the admin route patterns become absolute while the matched path is relative or vice versa, so routes such as `/admin/logout` stop matching. Projects without `serverURL` are unaffected, which hides the bug in default test setups. Context outside the diff: `createLocalReq.attachFakeURLProperties` treats `urlSuffix` as a relative path and prefixes serverURL itself (not in the diff).
- **Where it comes from:** real Payload bug, introduced in [`b82356b9b`](https://github.com/payloadcms/payload/commit/b82356b9bf), fixed in [`471cd1b24`](https://github.com/payloadcms/payload/commit/471cd1b24dd04fcb62562c008b7d3104b607ee40).

### #9 Upload files to cloud storage after validation instead of before

- **Id:** HP09. **Difficulty:** hard. **Kind:** library traps.
- **Where:** `packages/plugin-cloud-storage/src/hooks/afterChange.ts:16,47-50,65` (handleUpload called from afterChange with `data: doc`, returns `doc`); `packages/plugin-cloud-storage/src/plugin.ts:119-122` (hook registered as afterChange). Other files involved: `packages/storage-uploadthing/src/handleUpload.ts:44-45` (sets `data._key`, `data.filename`), `packages/storage-vercel-blob/src/handleUpload.ts:34` (sets `data.filename`)
- **What goes wrong:** Storage adapters' `handleUpload` mutate the `data` object they receive (UploadThing writes `_key` and the stored `filename`, Vercel Blob rewrites `filename`). In a `beforeChange` hook those mutations become part of the write; in an `afterChange` hook the document is already saved and the hook's return value only changes the API response. After this change, UploadThing/Vercel Blob (and custom adapters relying on the same contract) upload the file but the DB keeps the stale filename / no `_key`, so later reads, URL generation and deletes point at the wrong object. Context outside the diff: the adapters' handleUpload implementations in other packages mutate `data`, and Payload's afterChange return value is not persisted (framework hook semantics).
- **Where it comes from:** real Payload bug, introduced in [`502947bcc`](https://github.com/payloadcms/payload/commit/502947bcc3), fixed in [`7d80d21ab`](https://github.com/payloadcms/payload/commit/7d80d21abda447c5833302db674a17b36a8ea64d).

### #10 Respect collection generateFileURL when storing file URLs

- **Id:** HP10. **Difficulty:** medium. **Kind:** logic edge cases.
- **Where:** `packages/plugin-cloud-storage/src/hooks/afterRead.ts:20-35` (generateFileURL moved inside `if (disablePayloadAccessControl && filename)`), `packages/plugin-cloud-storage/src/hooks/beforeChange.ts:16` (early return when `!disablePayloadAccessControl`). Other files: `packages/plugin-cloud-storage/src/types.ts:107` (`disablePayloadAccessControl?: true`, off by default)
- **What goes wrong:** Previously afterRead always applied a user-supplied `generateFileURL`; the PR nests it under the `disablePayloadAccessControl` check so it shares a branch with `adapter.generateURL`. Since that option is off by default, every project that serves files through Payload but customises URLs (CDN domain, image proxy) silently gets Payload's default URLs again, on reads and on save. Context outside the diff: none much: visible in the afterRead hunk, but knowing that `disablePayloadAccessControl` defaults to off (types.ts / plugin.ts) makes it clear.
- **Where it comes from:** real Payload bug, introduced in [`9089d3221`](https://github.com/payloadcms/payload/commit/9089d32210), fixed in [`6c5611cf8`](https://github.com/payloadcms/payload/commit/6c5611cf8e7bc211a86c966e1c422a18b04c663b).

## Answer key: the clean pull requests

- **[#2](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/2) Check reserved field names during the main field sanitization pass** (HPC1). Real Payload commit [`93d79b9c6`](https://github.com/payloadcms/payload/commit/93d79b9c62). We found no later upstream fix when we picked it.
- **[#4](https://github.com/rajeshdavidbabu/review-bakeoff-payload/pull/4) Add a helper to sanitize user data used in email templates** (HPC2). Real Payload commit [`9f1bff57c`](https://github.com/payloadcms/payload/commit/9f1bff57c1). We found no later upstream fix when we picked it. Both reviewers reported real defects here. One of them: `&` in a name comes out as `amp`, which we confirmed by running the function. The label "clean" only means that no later upstream commit fixed the change when we picked it.

## Limits

- **We built this test.** We make one of the two reviewers (Claude with our own instructions). We chose the pull requests and the bugs.
- **The new rule was written after the first results**, and then tested on the same pull requests. Its two examples come from `review-bakeoff-umami` #8 and #3. The new-rule numbers show what the rule does here, not what it would do on new code.
- **2 of the 41 bugs in the first sample were added after the reviews.** `review-bakeoff-umami` #8 and #3 (RC1 and RC2) were picked as clean. Reviewers reported problems, we checked them against the code, and both then counted as bugs. For all other bugs, the bug and its difficulty were written down before any review ran.
- **Both judges are Claude models**: Opus 5.5 with the full review, Sonnet 5.5 with an anonymous version. The tables show the first judge. A `*` marks results where the second judge gave a different answer.
- **CodeRabbit's plan changed during the test.** Its first 3 reviews ran under the limit for public repositories, then came the free trial of the Advanced plan. After the trial credits ran out on 25 December, the last 23 runs used the free plan for public repositories (all in `review-bakeoff-nuxt` and `review-bakeoff-mikro-orm`). CodeRabbit ran with default settings.
- **Our reviewer ran on Sonnet 5.5 and Opus 5.5**, on our own machine, not on GitHub. We posted the old-rule reviews afterwards. The new-rule reviews are only in the file in this repository.
- **Lockfiles and other generated files were left out.** Changes to lockfiles are missing from the pull requests in all six repositories with upstream code. In the hard tier, changes to test snapshots are missing too. CodeRabbit reported some of them as missing, which is correct. Two of its first-run blocks rest only on that: `review-bakeoff-excalidraw` #4 and `review-bakeoff-nuxt` #7.
- **Repeat runs are not equal.** CodeRabbit's runs 2 and 3 ran on the same pull request and can carry earlier findings forward. Our runs start fresh each time. CodeRabbit ran once on most pull requests, three times on 18.
- **Times were measured on different pull requests.** CodeRabbit, from request to posted review: median 5.2 minutes on the first sample (66 reviews) and 8.0 minutes on the hard tier (54 reviews). Ours, from the start of the GitHub run to the posted verdict: median 68 seconds, on 342 runs on other pull requests that are not public. No pull request has both times.
- The upstream projects are public, so both reviewers may have seen the later fixes in training data.

## Licence

Payload is used under its MIT licence. The licence file and copyright notices in this repository are unchanged. This repository is not affiliated with or endorsed by the Payload project. Please send contributions and bug reports about Payload itself to the upstream project. CodeRabbit is a product of its owner. We are not affiliated with it.
