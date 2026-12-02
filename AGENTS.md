# AGENTS.md

Design notes for `@formulavize/cli-formulavize`. Read this before changing how
the CLI resolves renderers, reads imports, or builds — it is the one
formulavize package that runs under node's ESM loader rather than through a
bundler, so several things that a bundler would forgive break here.

## Project overview

This package renders a `.fiz` recipe to a file from the command line. It was
extracted from `editor-formulavize`'s `src/cli/` and
`src/renderers/headlessRenderers.ts` with its history intact. It exists
because the CLI is not part of the editor: it shares the compiler frontend and
the renderers with the app, but none of the app.

It is the **host** on this side of the renderer boundary — the role `App.vue`
plays in the editor. It supplies the single copy of the compiler frontend,
registers the renderers it knows about, and asks the resolved one to draw.

## Setup

Node >= 26, pnpm >= 12.

```sh
pnpm install
```

Installing from inside the `project_fviz` development overlay needs
`--ignore-workspace`, or pnpm walks up and writes the parent's lockfile:

```sh
pnpm install --ignore-workspace
```

That flag also makes pnpm ignore this repo's `pnpm-workspace.yaml`, so the
install ends with `ERR_PNPM_IGNORED_BUILDS` for esbuild **even though the
settings that allow it are right there in the file**. The install itself
completed; the error is local noise. CI checks out this repo alone, where the
file is read and the install is clean. Confirm a change to it the way CI will
by copying the repo outside the overlay and running
`pnpm install --frozen-lockfile` there.

## Build and test commands

```sh
pnpm build         # tsc -p tsconfig.build.json -> dist/
pnpm dev           # tsx src/cliMain.ts, for running src/ without a build
pnpm test          # vitest run
pnpm test:watch    # vitest
pnpm test:format   # prettier . --check
pnpm format        # prettier . --write
pnpm all           # run-s build test
```

## Package boundary

**This package is the node-side host and nothing else.** Keep out:

- **Anything the editor needs.** No Vue, no components, no CodeMirror
  extensions, no editor state. A feature both the app and the CLI need belongs
  in the compiler frontend, the renderer contract, or a renderer — not here
  and in the app twice.
- **Any renderer's vocabulary.** The CLI never names a cytoscape property, a
  layout key or a style tag. It derives `--format`'s choices from what the
  registered descriptors declare, so a renderer that brings a format of its own
  needs no change here.
- **Compiler internals.** Source goes in through `Compiler`; what comes back is
  a `Dag` and a list of diagnostics.

### Dependency rules

The compiler frontend's peers (`@codemirror/language`, `@codemirror/lint`,
`@codemirror/state`, `@formulavize/lang-fiz`, `@lezer/common`) and the renderer
packages' peers (`@formulavize/compiler-frontend-fiz`,
`@formulavize/renderer-api-formulavize`) are **dependencies of this package**,
because the host is what supplies them. Two copies of the compiler frontend
would make `Dag` two unrelated types and break every signature across the
renderer boundary; check with
`ls -d node_modules/.pnpm/@formulavize+compiler-frontend-fiz*`, which must
print exactly one directory.

`jsdom` and `@napi-rs/canvas` are optional peers of the cytoscape renderer,
reached only by its `./headless` subpath. They are real dependencies here
because this is the caller that reaches it.

**`vue` is not a dependency of this package at all**, and must not become one.
Nothing the CLI imports needs it: `./headless` and `./meta` carry no component.
That is only installable because both renderer packages declare `vue` as an
**optional** peer, which they do from **1.0.1** onward — which is why their
ranges here are `^1.0.1` and not `^1.0.0`. Loosening either range back would
make npm pull the whole Vue runtime into a terminal-only install (measured: 52
packages instead of 29 for the cytoscape renderer).

## Architecture

Flat `src/`, one module per file:

| Module                 | Holds                                                             |
| ---------------------- | ----------------------------------------------------------------- |
| `cliMain.ts`           | The `fviz` entry point: argument parsing, compile, resolve, write |
| `headlessRenderers.ts` | The renderers the CLI registers                                   |
| `nodeSourceFetcher.ts` | How an import resolves without a page origin                      |
| `index.ts`             | The barrel, for the two modules that are reusable                 |

`dist/cliMain.js` is the `bin`. The shebang at the top of `cliMain.ts` is load
bearing and `tsc` carries it through to the emitted file.

### Why `headlessRenderers.ts` lives here and not in the editor

It is the CLI's registration list, the counterpart of the app's
`defaultRenderers.ts`. It holds **descriptors, not plugins**: a plugin carries
a Vue component that reaches for `window` the moment it is imported, which
would drag the browser rendering stack into a terminal.

A renderer that cannot draw without a browser still belongs in that list,
carrying no `renderHeadless`. Registering it is what lets a recipe asking for
it resolve to it and be reported, rather than falling through to a renderer the
recipe never asked for.

### Why the build is `nodenext` and the base config is not

`tsconfig.build.json` overrides `module` and `moduleResolution` to `nodenext`
so the build resolves imports the way the thing that runs them does. Relative
imports in `src` therefore **must carry `.js`** (`./headlessRenderers.js`), and
the build is what enforces it. The base `tsconfig.json` stays on
`bundler` resolution for vitest and the editor tooling, which resolve the
`src/*` alias the tests use.

`"types": ["node"]` is set in the base config deliberately: TypeScript 6 no
longer pulls in every `@types` package implicitly, and without it every
`node:*` import and every `process` reference fails to resolve.

`tsconfig.build.json` resets `"paths": {}`, because emitted JavaScript cannot
carry a path alias.

Neither tsconfig carries comments. `tsc` reads them as JSONC and would accept
them, but `JSON.parse`, `jq` and `json.load` all fail on a commented file, and
no other tsconfig in the formulavize repos has them. **This file is where that
reasoning lives instead** — explain a compiler option here, not in the JSON.

### Imports without an origin

`nodeSourceFetcher.ts` is the one module that touches `node:fs`. It is why the
compiler frontend takes an injectable `FetchSourceFn` rather than fetching for
itself: the browser default resolves `@ "lib.fiz"` against the page origin,
which does not exist in a terminal, so here it resolves against the directory
of the recipe being compiled. Absolute `http(s)` locations still go over the
network and `file:` URLs are read from disk.

## Testing instructions

`tests/unit/*.test.ts`, run by vitest. Tests import through the `src/*` alias
(`src/nodeSourceFetcher`), not relatively.

`cliMain.ts` calls `main()` at the top level, so importing it runs it; it is
covered end to end instead, by CI running the **built** `dist/cliMain.js`
against `tests/samples/minimal_renderer_sample.fiz`. Keep that step: a missing
`.js` on a relative import, or a named import of a CommonJS module, survives
both vitest and a bundler and only fails under node's ESM loader. The minimal
renderer is used there because it draws without a canvas backend.

## Commit and PR guidelines

Conventional commits; they feed release-please, which opens the version-bump PR.

## Publishing

Manual, as with the other formulavize packages:

```sh
pnpm install && pnpm build && pnpm test
pnpm publish --access public
```

This package is **last in the release order**: it depends on the compiler
frontend, the renderer contract and both renderers, and nothing depends on it.
Those dependencies resolve from the registry, not through a workspace link
(`link-workspace-packages` is off in the development overlay), so local edits
to a sibling are invisible here until it is published — or until its tarball is
installed on purpose for local verification:

```sh
cd ../renderer-cytoscape-formulavize && pnpm pack --pack-destination /tmp/tb
# point this package's dep at file:/tmp/tb/<name>-<version>.tgz
cd ../cli-formulavize && pnpm install --ignore-workspace
```

Swap the range back to `^x.y.z` before committing.
