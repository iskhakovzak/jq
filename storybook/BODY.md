Closes #

<!-- If your PR is related to an issue, provide the number(s) above; if it resolves multiple issues, be sure to break them up (e.g. "closes #1000, closes #1001"). -->

<!--

Thank you for contributing to Storybook! Please submit all PRs to the `next` branch unless they are specific to the current release. Storybook maintainers cherry-pick bug and documentation fixes into the `main` branch as part of the release process, so you shouldn't need to worry about this. For additional guidance: https://github.com/storybookjs/storybook/blob/next/docs/contribute/index.mdx

-->

## What I did

<!-- List the important changes: those that address the issue and need a reviewer's attention. Write one bullet per change, each on a single line. -->

- Vue props typed as a union of number literals, alone or with string literals (`level: 1 | 2 | 3`, `cols: 2 | 'auto'`), now get a radio or select control. They fell back to the JSON object control.
- String literals that contain a quote, a backslash or an escape now keep their exact value as an option. `'13"'` was offered as `13\`, and `'\t'` as a backslash followed by `t`.

I searched the open and closed issues and found none for this.

<details>
<summary>Detailed changes</summary>

<!-- Describe the changes more broadly: how the important changes work, plus supporting changes such as refactors, renames, and test or fixture updates. -->

`vue-component-meta` gives each member of a union as the text TypeScript prints for it: `2`, `"auto"`, `"13\""`. `isSelectableUnionSchema` only accepted text in double quotes, so one number made the whole union unselectable, and `selectableValue` removed every `"` without decoding the escapes. Both now read the text with `JSON.parse`, as `selectableValue` already did for TS enum members.

- `boolean | 'x'`, `number | 'a'`, bigint literals and template literal types convert as before.
- TypeScript prints `'\0'` and `'\v'` with escapes that JSON does not have. A union with one of those now gets the object control instead of an option with the wrong value.
- A union with a number and a string of the same text (`1 | '1'`) keeps the object control, because Controls tells options apart by their text.
- One harness snapshot changes: `level?: 2 | 3` in `CardHeader.vue` is now recorded as an enum of `2` and `3`.

</details>

## Checklist for Contributors

### Testing

<!-- Please check (put an "x" inside the "[ ]") the applicable items below to communicate how to test your changes -->

#### The changes in this PR are covered in the following automated tests:

- [ ] stories
- [x] unit tests
- [ ] integration tests
- [ ] end-to-end tests

#### Manual testing

> [!CAUTION]
> This section is mandatory for all contributions. If you believe no manual test is necessary, please state so explicitly. Thanks!

<!-- Please include the steps that a human maintainer should follow, so they can verify that your changes work. For example:

1. Run a sandbox for template, e.g. `pnpm task --task sandbox --start-from auto --template react-vite/default-ts`
2. Open Storybook in your browser
3. Access X story

Do not describe how YOU tested the PR code, but how a separate maintainer should do so. A good manual test often mirrors reproduction steps provided in an issue.

-->

1. Run a Vue sandbox: `pnpm task --task sandbox --start-from auto --template vue3-vite/default-ts`
2. Add `src/stories/Heading.vue` to the sandbox:

   ```vue
   <script setup lang="ts">
   defineProps<{
     level: 1 | 2 | 3;
     delimiter?: ',' | ';' | '\t';
     screen?: '13"' | '15"';
   }>();
   </script>

   <template>
     <pre>{{ JSON.stringify({ level, delimiter, screen }) }}</pre>
   </template>
   ```

3. Add `src/stories/Heading.stories.ts`:

   ```ts
   import Heading from './Heading.vue';

   export default { component: Heading };
   export const Default = { args: { level: 2 } };
   ```

4. Start it with `pnpm storybook` in `../storybook-sandboxes/vue3-vite-default-ts`. Open the `Default` story and its Controls panel. `level` has the radio options 1, 2 and 3, with 2 selected. On `next` it is a JSON text field.
5. Pick the last option of `delimiter` (a tab, so its label looks empty) and of `screen`. The story shows `"delimiter":"\t"` and `"screen":"15\""`. On `next` it shows `"delimiter":"\\t"` and `"screen":"15\\"`.

#### AI disclosure

I used Claude (Claude Code) to find this bug and to write the fix, the tests and this description.

### Documentation

<!-- Please check (put an "x" inside the "[ ]") the applicable items below to indicate which documentation has been updated. -->

- [ ] Add or update documentation reflecting your changes
- [ ] If you are deprecating/removing a feature, make sure to update
      [MIGRATION.MD](https://github.com/storybookjs/storybook/blob/next/MIGRATION.md)

## Checklist for Maintainers

- [ ] When this PR is ready for testing, add a `ci:focus`, `ci:normal`, or `ci:daily` GitHub label. `ci:focus` runs the typecheck, unit tests, and lint for the changed files, the docs check when `docs/` changes, Chromatic on the internal Storybook, the end-to-end jobs whose paths changed, and one sandbox in full for each changed framework, renderer, builder, or library (default `react-vite/default-ts`), plus Chromatic on the other sandboxes that load it, or on every sandbox when a core or addon template story changes, and builds docgen baseline sandboxes that load a changed package or all of them when shared docgen inputs change. `ci:normal` and `ci:daily` run the sandbox sets in `code/lib/cli-storybook/src/sandbox-templates.ts`. Add `ci:windows` to also run the Windows jobs, or on its own to iterate on Windows failures; it does not report `circleci-completion`, so a PR cannot merge on it alone.
- [ ] Declare whether manual QA will be needed for this PR during the next release, through `qa:needed` or `qa:skip`
- [ ] Make sure this PR contains **one** of the labels below:
   <details>
     <summary>Available labels</summary>

  - `bug`: Internal changes that fixes incorrect behavior.
  - `maintenance`: User-facing maintenance tasks.
  - `dependencies`: Upgrading (sometimes downgrading) dependencies.
  - `build`: Internal-facing build tooling & test updates. Will not show up in release changelog.
  - `cleanup`: Minor cleanup style change. Will not show up in release changelog.
  - `documentation`: Documentation **only** changes. Will not show up in release changelog.
  - `feature request`: Introducing a new feature.
  - `BREAKING CHANGE`: Changes that break compatibility in some way with current major version.
  - `other`: Changes that don't fit in the above categories.

   </details>

<!-- CANARY_RELEASE_HEADING -->
## 🦋 Canary Release - 🚫 Not run
<!-- CANARY_RELEASE_HEADING -->

<!-- CANARY_RELEASE_SECTION -->

This PR does not have a canary release associated.

In-repo PRs: add the `ci:canary` label. Later pushes republish while the label remains.

Fork PRs: the label does nothing (a later push must not auto-publish). A maintainer publishes from this repository with [Run workflow](https://github.com/storybookjs/storybook/actions/workflows/publish-canary.yml) and the `pr` input. `branch` and `sha` are optional; if more than one is set, they must be the same commit. The fork author does not need to do anything.

<!-- CANARY_RELEASE_SECTION -->

<!-- BENCHMARK_SECTION -->
<!-- BENCHMARK_SECTION -->
