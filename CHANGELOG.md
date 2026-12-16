# Changelog

All notable changes to this project will be documented in this file.

## [1.1.12] - 2026-12-16

### Changed

- The ES module and CommonJS builds now use the updated Vue toolchain. Both still support Node.js 20.19 with VueUse 14, and the Zod 3 and 4 peer ranges are unchanged.

## [1.1.11] - 2026-11-27

### Fixed

- `createForm({ class: User })`, as the README shows it, now type-checks. The options of `createForm()` used the type of their `factory` option as the type `class` builds, so `class` only accepted a constructor whose instances were factory functions. The class was already applied at runtime.
- An unannotated callback in the options of `createForm()`, such as `onInvalid: error => ...`, no longer gets an implicit `any` parameter, and neither does one in the options of `useForm()` with a union of schemas (`useForm(flag ? a : b)`). The options were computed for each schema of the union, Zod 3 and Zod 4 in the plugin, which gave every callback a union of function types that TypeScript cannot type a parameter from. Such a callback now receives the data or the errors of either schema.
- The `ctx` of an ad-hoc `superRefine` (the `VvForm` prop, or the option of `validate()` and `submit()`) is the refinement context of the schema's Zod version, and with Zod 4 it is built on the parsed data, so `ctx.value` is typed. It was the union of both versions, built on the schema: annotating `ctx` as `z.RefinementCtx` failed to type-check, and `ctx.value` did not exist.
- `VvZodError` in `src/types.ts` is typed as each Zod version types the error of a failed parse, by the schema's input in Zod 3 and by its output in Zod 4, instead of by the schema itself.

### Changed

- Options typed explicitly as `FormComposableOptions<A | B, Type>` for a union of schemas take callbacks that accept the data of both, where a callback written for one of them type-checked before. Options passed straight to `useForm()` still accept it.
- A `superRefine` for a Zod 4 schema whose `ctx` is annotated with the old type, the union of both versions' contexts built on the schema, no longer type-checks: annotate it as `z.RefinementCtx` or leave it to inference.

### Deprecated

- The `factory` option of `createForm()`. The library never read it: the form data is built with `class`, in the plugin as in `useForm()`. The skill shipped in `skills/` described `factory` as the plugin's way to build the data, and now describes `class`.

## [1.1.10] - 2026-11-27

### Fixed

- A Zod 3 schema wrapped in `z.preprocess()` is now inferred as its object, and any other Zod 3 schema as the data Zod 3 infers for it. `InferSchema` recognised Zod 3 by a list of wrappers around an object (`.optional()`, `.nullable()`, `.default()`, and `refine`, `superRefine` or `transform` on top of them) and read any other Zod 3 schema as `unknown`: `formData` lost its type, and the `name` of every `VvFormField` was typed `never`, failing `vue-tsc` on a valid field. A preprocess missed the list because it takes `unknown` as input; `.pipe()`, `.catch()`, `.brand()`, `.readonly()`, `z.lazy()`, unions, intersections, a schema annotated as `z.ZodType<T>` and an optional refined or preprocessed object were not in it at all. Zod 4 schemas were not affected.
- The formatted errors of a Zod 4 schema are now typed from the data it parses, as they already were with Zod 3. `InferFormattedError` handed Zod 4 the schema itself, so the tree had the keys of the schema object (`shape`, `def`, `~standard`) and `errors.value?.email` failed to type-check. This applies to `errors` from `useForm()`, the `onInvalid` option and the `errors` and `formErrors` of the slots. Like `formData`, the type follows the schema's output, so after a `.transform()` that reshapes the data it lists the reshaped fields; the errors at runtime keep the paths of the fields that failed, which a transform does not remap. The values at runtime were already right.

### Changed

- A form whose schema is typed as the bare `ZodTypeAny` of Zod 3 now gets the `any` that Zod 3 infers for it as its data, instead of `unknown`. In the options of `createForm()`, whose schema can be any `FormSchema`, the `onSubmit`, `onValid`, `onReset` and `onUpdate` options therefore also accept a callback that takes `Partial<any>`, while `factory` keeps its `Partial<unknown>` type.
- The library no longer uses `EffectType` and `$EffectType` in `src/types.ts`. They stay unchanged for deep imports of that file; neither is exported from the package entry.

## [1.1.9] - 2026-11-16

### Fixed

- `require('@volverjs/form-vue')` now returns the library in Node. It resolved the UMD build, which Node loads as an ES module inside a `"type": "module"` package, so it exported nothing and assigned the library to `globalThis['@volverjs/form-vue']` instead ([#136](https://github.com/volverjs/form-vue/issues/136)). A CommonJS build, `dist/index.cjs`, now backs the `require` condition of `exports` and `main`.
- CommonJS consumers type-checking with `moduleResolution: "node16"` or `"nodenext"` get CommonJS declarations (`.d.cts`). They only resolved the ES module declarations, which TypeScript reports as a module that cannot be `require()`d.

### Changed

- `main` points at `dist/index.cjs` instead of `dist/index.umd.js`, and the `default` condition of `exports` at `dist/index.es.js`. `dist/index.umd.js` is unchanged for `<script>` tags, and new `unpkg` and `jsdelivr` fields keep those CDNs serving it for the bare package URL.
- The declarations no longer reference `@vueuse/core`: `ignoreUpdates` in `InjectedFormData` is typed with a local `IgnoredUpdater` of the same shape. `@vueuse/core` ships ES modules only, so a CommonJS consumer on `module: "node16"` could not read that type.

## [1.1.8] - 2026-11-16

### Fixed

- The type declarations now resolve under `moduleResolution: "node16"` and `"nodenext"`. They imported each other without a file extension (`'./types'`), which those modes do not resolve in an ES module package, so most types silently became `any`: `formData` and `validate()` from `useForm()` lost their schema types, and `submit({ superRefine })` failed with implicit-any parameters ([#132](https://github.com/volverjs/form-vue/issues/132)).
- The declarations no longer reference `../node_modules/@vue/shared`, a path that only existed inside this repository. With `skipLibCheck: false` it was a compile error under every module resolution; otherwise the declared defaults of `VvFormField` and `VvFormFieldsGroup` were partly typed `any`.
- The declarations of `useForm()` no longer reference type parameters they never declare (`Schema_1`, `Type_1` and so on). With `skipLibCheck: false` that was 16 compile errors; otherwise `submit`, `clear` and `reset` in the default slot of `VvFormField`, `VvFormFieldsGroup`, `VvFormTemplate` and `VvFormWrapper` were typed `any`.
- `main` and `module` in `package.json` now point at files the build emits (`dist/index.umd.js` and `dist/index.es.js`). Both pointed at `dist/index.js`, which never existed. Resolvers that read `exports` were not affected.
- A `props` function on `VvFormField` or `VvFormFieldsGroup` that returns `undefined` no longer throws: the field renders with no extra props, as its signature always allowed.

### Changed

- `VvFormField` and `VvFormFieldsGroup` no longer declare a default for the `props` prop, nor `VvFormFieldsGroup` for `defaultValues`. Rendering is unchanged (a missing `props` forwards nothing, as the `{}` default did), but on a component instance `props` is now typed as possibly `undefined`.
- On a `VvFormWrapper` template ref, `readonly` is now the wrapper's own prop, and the effective value (the prop, or the form being readonly) is the new `isReadonly`. `setup()` returned the effective value as `readonly`, shadowing the prop, so inside a readonly form a ref reported `readonly: true` even when the wrapper's prop was `false`. The default slot's `readonly` and the form's `wrappers` map still report the effective value.
- Updated dev dependencies, including `@antfu/eslint-config` (`^9.5.1` → `^10.0.0`), `happy-dom` (`^20.14.5` → `^21.0.4`), Vue (`3.5.43` → `3.5.45`), `@volverjs/ui-vue` (`^0.0.22` → `^0.0.26`), Vitest (`^5.0.1` → `^5.1.0`), `vite` (`8.3.0` → `8.3.8`) and `pnpm` (`12.4.2` → `12.21.0`). TypeScript stays on v6, for the same reason as in 1.1.7.

## [1.1.7] - 2026-09-17

### Changed

- The `@vueuse/core` peer dependency now accepts v15 (`^14.0.0` → `^14.0.0 || ^15.0.0`). The library only uses `throttleFilter`, `watchIgnorable` and the `IgnoredUpdater` type, none of which changed in v15.
- The `@volverjs/ui-vue` peer dependency now accepts the whole 0.0 series from 0.0.10 (`^0.0.12` → `>=0.0.10 <0.1.0`). A caret range on a `0.0.x` version resolves to that exact patch, so `^0.0.12` pinned consumers to 0.0.12 alone. The library only imports the eight `vv-*` subpaths, which every release since 0.0.10 exports.
- Updated dev dependencies, including Vitest (`^4.1.9` → `^5.0.1`), `@vueuse/core` (`^14.3.0` → `^15.0.0`), `@volverjs/ui-vue` (`^0.0.15` → `^0.0.22`), Vue (`3.5.39` → `3.5.43`), `vite` (`8.1.0` → `8.3.0`) and `pnpm` (`11.9.0` → `12.4.2`). TypeScript stays on v6: v7 drops the programmatic API until 7.1, which both `typescript-eslint` and `unplugin-dts` need.

## [1.1.6] - 2026-09-17

### Fixed

- The ad-hoc `superRefine` is now actually applied. It was accepted as a `VvForm` prop and as an option of `validate()` and `submit()`, and documented as working, but `validate()` only ever read `options.fields` and parsed against the bare schema, so the refinement never ran. Only a `.superRefine()` declared on the schema itself had any effect. The refined schema is cached per refinement function, because rebuilding it discards the parser Zod compiled for it (measured at roughly 8x per parse, which continuous validation pays on every throttled update).
- The `superRefine` and `validateFields` props now reach every entry point that validates the form. They were forwarded only by the native submit and by the continuous-validation watcher, so the exposed `validate()`, the `validate` and `submit` passed to the default slot, the injected ones (which `VvFormWrapper`, `VvFormFieldsGroup`, `VvFormField` and `VvFormTemplate` all hand to their own slots), and `VvFormWrapper.validateWrapper()` silently validated without them. A form could therefore report a successful submission for data its cross-field rule rejects. An explicit `superRefine` argument still wins over the prop.
- `validate()` with `validateFields` no longer leaves the form invalid when none of the parse issues belongs to the requested fields. It cleared the errors and returned `true` while `status` stayed `invalid`, so the `invalid` computed stayed `true`. `status` is now `unknown`, so no event is emitted for a partial pass and the `invalid` computed is `false`. Consumers that listen for the `invalid` event will no longer receive it in that case.
- The `submit` passed to the default slot now honours the `superRefine` and `validateFields` props, like the native submit already did. It used to bypass both.

### Changed

- Zod 3 is now supported without importing it. `zod/v3` was imported at the top of `src/utils.ts` for a single `ZodError` constructor, so every consumer pulled the Zod 3 runtime into its bundle, and the CJS and UMD builds hard-required the `zod/v3` subpath — `dist/index.umd.js` ran `require("zod/v3")` at load time and asked for a `zodV3` global that a Zod 4 consumer does not have. The class is now read off the error instance the parse already produced. Formatted error trees are unchanged, and a test asserts that neither built bundle references `zod/v3`.
- The internal `formatIssues()` helper takes the parse error as its second argument. It is not part of the package entry point, but `package.json` exposes `./src/*`, so a deep import of `@volverjs/form-vue/src/utils` would need updating.
- Updated dev dependency `zod` (`^4.4.3` → `^4.6.5`).

### Documentation

- A cross-field refinement does not run when a field failed its **type** check, on both Zod 3 and Zod 4: a type error aborts the parse of that field and Zod skips the object-level checks. It does run after a plain check failure such as `min()`. Documented in the README and in the agent skill.

## [1.1.5] - 2026-06-26

### Fixed

- `VvForm` now reliably emits the `reset` event (and runs `onReset`). Resetting the form mutated `formData`, which on a leading edge could re-trigger the throttled updates watcher and overwrite `status = reset` with `status = updated` before the event was emitted — a timing-sensitive race. The form-data reset is now wrapped in `ignoreUpdates`, so the `reset` status and event are preserved.

### Changed

- Updated dev dependencies, including `@volverjs/ui-vue` (`^0.0.12` → `^0.0.15`), Vue (`3.5.38` → `3.5.39`), `vite` (`8.0.16` → `8.1.0`) and `pnpm` (`11.7.0` → `11.9.0`).

### Added

- `volverjs-form-vue` agent skill (under `skills/`) documenting the library's API for AI coding assistants (not published to npm).

## [1.1.4] - 2026-06-16

### Fixed

- TypeScript declarations are now emitted at the `dist` root (`dist/index.d.ts`) instead of `dist/src/index.d.ts`, so the `types` entry in `package.json` resolves correctly. Consumers no longer get "Could not find a declaration file for module '@volverjs/form-vue'" (regression in `1.1.3`).

## [1.1.3] - 2026-06-15

### Added

- `defaultObjectByJSONSchema()` is now exported from the package entry point.

### Changed

- `defaultObjectBySchema()` refactored to share a single implementation between Zod v3 and v4 through an internal adapter (no behavior change), removing ~150 lines of duplicated logic.

### Fixed

- Exported `FormTemplateComponent` type now correctly references `VvFormTemplate` instead of `VvFormFieldsGroup`.
- `VvForm` external `modelValue` updates now go through the form data adapter, consistently applying schema defaults and the `class` option as on initialization (previously plain-cloned, bypassing the adapter).
- `pnpm run type-check` now passes: added ambient module declarations for `*.vue` and `@volverjs/style`.

## [1.1.2] - 2025-12-22

### Added

- `defaultObjectByJSONSchema()` support for `oneOf`, `allOf`, `const`;
- `defaultObjectByJSONSchema()` support for `type` as array (e.g. `["string", "null"]`);
- `defaultObjectByJSONSchema()` guard for empty `anyOf`/`oneOf` arrays;

### Fixed

- `defaultObjectByJSONSchema()` array without `items` now preserves `original` value instead of falling back to `schema.default`;
- `defaultObjectBySchema()` array with empty `[]` value now correctly preserved instead of being replaced with `defaultValue`;
- `defaultObjectBySchema()` array element type non-object now preserved correctly;
- `defaultObjectBySchema()` record with non-object `valueType` now preserves `originalValue` instead of being discarded;
- `defaultObjectBySchema()` `safeParse` no longer called when `originalValue` is `undefined`, avoiding unintended coercion;
- `VvFormFieldsGroup` `invalids` computed now correctly references `namesMap` instead of `namesKeysMap`;
- Dependencies update.

## [1.1.1] - 2025-09-23

### Fixed

- `ts-dot-prop` is no longer maintained, replaced with `dot-props`.
- `@volverjs/ui-vue` peer dependency updated to `^0.0.10`.

## [1.1.0] - 2025-09-16

### Added

- Support for Zod 4 from `zod@3.25.x` and `zod@4.x.x`.

### Fixed

- `VvFormFieldGroup` initial value;

## [1.0.0] - 2025-07-21

### Added

- `submit()` and `validate()` methods are now exposed directly by `useForm()`;
- `ignoreUpdates()` and `stopUpdatesWatch()` methods are now exposed by `useForm()` and in `VvForm` component default slot scope;
- `VvForm` component `tag` prop;
- `invalid` ref is now exposed by `useForm()`;
- `readonly` prop in `VvForm` component;
- `readonly` prop in `VvFormWrapper` component;
- Support for zod async refines with [`safeParseAsync()`](https://zod.dev/?id=safeparseasync).
- `VvFormTemplate` default slot scope for vvChildren;
- `reset()` method to `VvForm` component and `useForm()` to reset form values;
- `clear()` method to `VvForm` component and `useForm()` to clear errors;
- `VvFormWrapper` component `validateWrapper()` method for partial validation;
- `VvFormFieldsGroup` component for grouping fields;
- Custom form object constructor with `class` option in `useForm()` and `createForm()`;
- Expose `wrappers` Map in `useForm()` and `createForm()` to manage form wrappers;
- Singleton form with `scope` option in `useForm()` and `createForm()`.

### Changed

- `VvForm` prop `updateThrottle` is not available anymore, use `updateThrottle` option of `useForm()` instead;
- `submit()` and `validate()` methods of `VvForm` component now return a `Promise` of `boolean` instead of `boolean` directly;
- `continuos-validation` option is now `continuous-validation`.

## [0.0.14] - 2023-08-03

### Added

- Pass default slot to `VvFormTemplate` component from `VvForm` component with `template` prop;
- Expose type `FormSchema`;
- `template` prop to `VvForm` component;
- `template` option to `createForm()` and `useForm()` functions;
- Replace `vue-tsc` with `vite-plugin-dts` for types generation.

### Fixed

- `defaultObjectBySchema()` improved support for `ZodDefault` and `ZodArray`;
- Dependencies update.

## [0.0.13] - 2023-05-19

### Fixed

- `VvFormTemplate` and `VvFormField` support for `ref()` props;
- `VvFormField` datetime correct type is `datetime-local`.

### Added

- `@volverjs/ui-vue` to `v0.0.8-beta.4` and added to peerDependencies

## [0.0.12] - 2023-05-16

### Fixed

- `defaultObjectBySchema()` support for nested `ZodOptional`;

## [0.0.11] - 2023-05-16

### Fixed

- `VvFormField` type `select`

## [0.0.10] - 2023-05-03

### Fixed

- `VvForm` bug with emit update on zod parsed result;
- `defaultObjectBySchema()` support for nested `ZodEffects`;
- `defaultObjectBySchema()` safe parse of `ZodEffects`;
- `formFactory()` deprecated, use `useForm()` instead;
- Experimental components slots types;
- Typescript improvements.

### Added

- `validate()` method is now exposed by `VvForm` component;
- Add `formData` and `errors` to `VvFormWrapper` default slot scope;
- Add `validate()` and `submit()` to `VvFormWrapper` and `VvFormField` default slot scope;
- `VvFormTemplate` component for template based forms;
- `formFactory()` now export `errors`, `status` and `formData`;

## [0.0.9] - 2023-03-23

### Added

- Test: VvForm, VvFormWrapper, VvFormField

## [0.0.5] - 2023-03-17

### Fixed

- `defaultObjectBySchema` original value handling and validation;
- Dependency update;
- tsconfig.json new property `verbatimModuleSyntax` replaces `isolatedModules`, `preserveValueImports` and `importsNotUsedAsValues`.

### Added

- `defaultObjectBySchema` tests.

## [0.0.4] - 2023-03-16

### Doc

Update docs with:

- `continuousValidation` prop/option;
- Nested `VvFormField`.

## [0.0.3] - 2023-03-15

### Fixed

- Manage Zod `superRefine` validation.

### Added

- Continuous validation feature available with `continuousValidation` option.

## [0.0.2] - 2023-03-10

### Fixed

- Remove of unused dependencies.

### Added

- Types of components.

## 0.0.1 - 2023-03-09

### Added

- `createForm` function to create a Vue 3 plugin for a set of globally defined options and components.
- `useForm` function to create a form from a Zod schema inside a component.
- `formFactory` function to create a form from a Zod schema outside of a component.
- README, CHANGELOG and LICENSE files.

[1.1.11]: https://github.com/volverjs/form-vue/compare/v1.1.10...v1.1.11
[1.1.10]: https://github.com/volverjs/form-vue/compare/v1.1.9...v1.1.10
[1.1.9]: https://github.com/volverjs/form-vue/compare/v1.1.8...v1.1.9
[1.1.8]: https://github.com/volverjs/form-vue/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/volverjs/form-vue/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/volverjs/form-vue/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/volverjs/form-vue/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/volverjs/form-vue/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/volverjs/form-vue/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/volverjs/form-vue/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/volverjs/form-vue/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/volverjs/form-vue/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/volverjs/form-vue/compare/v0.0.14...v1.0.0
[0.0.14]: https://github.com/volverjs/form-vue/compare/v0.0.13...v0.0.14
[0.0.13]: https://github.com/volverjs/form-vue/compare/v0.0.12...v0.0.13
[0.0.12]: https://github.com/volverjs/form-vue/compare/v0.0.11...v0.0.12
[0.0.11]: https://github.com/volverjs/form-vue/compare/v0.0.10...v0.0.11
[0.0.10]: https://github.com/volverjs/form-vue/compare/v0.0.9...v0.0.10
[0.0.9]: https://github.com/volverjs/form-vue/compare/v0.0.5...v0.0.9
[0.0.5]: https://github.com/volverjs/form-vue/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/volverjs/form-vue/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/volverjs/form-vue/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/volverjs/form-vue/compare/v0.0.1...v0.0.2
