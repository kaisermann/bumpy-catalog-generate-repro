# bumpy: check demands a bump file that generate can't produce

One workspace (`packages/foo`) consumes `react` via `catalog:`. The `bump-catalog-entry` branch has a single commit that bumps the catalog entry in `.yarnrc.yml` from `^18.3.0` to `^18.3.1`.

## Repro

```sh
git clone https://github.com/kaisermann/bumpy-catalog-generate-repro
cd bumpy-catalog-generate-repro
git checkout bump-catalog-entry
yarn install

yarn bumpy check
yarn bumpy generate
```

## Output (bumpy 1.18.1)

`check` flags the catalog consumer and demands a bump file:

```
error 1 changed package(s) missing bump files:

  bumpy-catalog-generate-repro-foo

Run `bumpy add` to create a bump file, or `bumpy add --empty` if no release is needed.
```

`generate` skips the very commit that made `check` fail:

```
=> Scanning commits on this branch (vs main)...
  Found 1 commit(s)
  Skipping (no matching packages): Bump react catalog entry to ^18.3.1
info No package bumps detected from commits.
```

`check` finds the consumers through its catalog diff, but `generate` maps commit files to packages by directory containment, and `.yarnrc.yml` lives at the root, inside no package.
