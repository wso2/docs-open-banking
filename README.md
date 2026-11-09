# docs-open-banking

The Open Banking (Financial Services) documentation for Choreo Labs Docs, published at https://choreolabs.com/documentation.

## Write on the docs-v2 branches

Write on `docs-v2`, and `docs-v2-3.0.0` for Open Banking 3.0.0, and open your pull requests to the branch that holds the Edition. That is the content Choreo Labs Docs is built from.

The legacy branches keep the old site until it goes offline. Nothing converts them any more: a change made on a legacy branch after its cutover tag does not reach Choreo Labs Docs. Make that change on `docs-v2` too.

| Legacy branch | Converted up to the tag |
|---|---|
| `master` | `docs-v2-cutover/master` |
| `3.0.0` | `docs-v2-cutover/3.0.0` |

To list the changes made on a legacy branch after its cutover tag:

```bash
git fetch origin --tags
git log --oneline docs-v2-cutover/master..origin/master
git log --oneline docs-v2-cutover/3.0.0..origin/3.0.0
```

## Layout

| Branch | Doc space folder | Edition folders |
|---|---|---|
| `docs-v2` | `financial-services/` | `4.0.0/` (Open Banking 4.0.0) |
| `docs-v2-3.0.0` | `financial-services/` | `3.0.0/` (Open Banking 3.0.0) |

Each Doc space folder holds:

- `docspace.yaml`, the Doc space manifest: its Editions, their order and its menus.
- One Edition folder per Edition, each with:
  - `edition.yaml`: which Edition the folder is (Doc space, id, name, variables). The tools read this file, not the folder's name or the branch's name.
  - `docs/`: the pages. The folders are the menu.
  - `assets/`: images and downloads.
  - `redirects.yaml`: pages that moved.

A `next/` folder is the next version, not published yet.

## Preview your change

You need Node.js 22 or later. No login is needed: the tools are the public npm package `@choreolabs/docs`.

```bash
npx @choreolabs/docs preview <doc space>/<edition folder>
```

For example, `npx @choreolabs/docs preview financial-services/4.0.0`. It serves the Edition at http://localhost:3000, in the menus of the published site, and reloads when you save.

## Check your change

```bash
npx @choreolabs/docs check <doc space>/<edition folder> --base origin/docs-v2
```

It runs the checks a pull request runs. The last line says `Result: pass` or `Result: fail`. Pull requests have no automatic checks yet; they come with the next Platform release.

## Notes for this repo

- `tools/config-catalog-generator-is/` and `tools/config-catalog-generator-apim/` generate the configuration catalogs: run `npm install && npm run build` in one, then copy its `dist/config-catalog.md` over `financial-services/<version>/docs/references/config-catalog-is.mdx` (or `-apim.mdx`).

## Help

`npx @choreolabs/docs help` lists the tasks and the commands; `npx @choreolabs/docs help write-a-page` is the place to start. Agents: see `AGENTS.md`.

Licensed under the Apache License 2.0 (`LICENSE`).
