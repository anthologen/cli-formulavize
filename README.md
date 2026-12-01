# @formulavize/cli-formulavize

The command line renderer for [formulavize](https://github.com/formulavize).
It compiles a `.fiz` recipe and writes the drawing to a file, with no browser
and no editor involved.

```sh
pnpm add -g @formulavize/cli-formulavize
fviz recipe.fiz -o recipe.svg
```

## Usage

```
Usage: fviz [options] <input.fiz>

Render a .fiz recipe to a file

Arguments:
  input                 Input .fiz recipe file

Options:
  -o, --output <path>   Output file path (default: <input>.<format> in cwd). The
                        extension sets the format unless --format is given.
  -f, --format <fmt>    png | jpg | svg | txt (default: inferred from --output,
                        else the renderer's own default)
  -s, --scale <number>  Scaling factor; 1 == the app's 100% (default: 1)
  --theme <mode>        light | dark (default: light)
  --no-descriptions     Do not render node/edge description text
  -h, --help            Show this help
```

Exit code is `0` on success, `1` on a read failure, a compilation error, or a
renderer that cannot draw what was asked. Compilation warnings are printed to
stderr but do not fail the run.

### The recipe picks the renderer

A recipe's own `^<name>{ }` directive selects the renderer here exactly as it
does in the editor, resolved by the same `RendererRegistry`:

```fiz
^minimal {}

data = load()
process(data)
```

```sh
fviz recipe.fiz          # writes recipe.txt, the minimal renderer's format
fviz recipe.fiz -o x.svg # the cytoscape renderer, the default when none is named
```

A recipe naming a renderer that cannot draw outside a browser is **reported**,
not quietly drawn by another one.

### Imports resolve against the recipe

A browser resolves `@ "lib.fiz"` against the page origin; there is no origin
here, so a relative import is read from the directory the recipe itself lives
in. Absolute `http(s)` locations are still fetched over the network, and
`file:` URLs are read from disk.

## Install

Requires Node >= 26.

The compiler frontend and the renderers are ordinary dependencies of this
package — it is the host that supplies the one copy of
`@formulavize/compiler-frontend-fiz`, so `Dag` is a single type across the
renderer boundary.

## Development

```sh
pnpm install
pnpm build         # tsc -> dist/ (ESM + .d.ts), dist/cliMain.js is the bin
pnpm dev recipe.fiz -o out.svg      # run src/ directly through tsx
pnpm test          # vitest
pnpm test:format   # prettier --check
pnpm all           # build then test
```

Requires Node >= 26 and pnpm >= 12. See `AGENTS.md` for the design notes.
