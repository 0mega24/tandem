# Workspace files

tandem writes the files that make your build tools use the repos of a space: a `go.work` for Go,
a `[patch]` table for Cargo, a workspace file for pnpm. [Generators](generators.md) lists them
all.

A generator writes files only when two or more repos of the space need connecting. tandem does
not run builds and does not install dependencies.

## Choose the generators

```sh
tdm generate --list                              # what there is, and what is on
tdm new my-feature api shared --generate=go,rust
tdm new my-feature api shared --no-generate
```

The space keeps its set for `add`, `remove` and `generate`. `generate.enabled` in the
[config](configure.md) sets it for new spaces.

## Write them again

`tdm add` and `tdm remove` update the files. After you add a module to a repo, update them
yourself. `--dry-run` (`-n`) shows the difference first and writes nothing:

```sh
tdm generate --dry-run my-feature
tdm generate my-feature
```

## Your changes are safe

tandem replaces a file only when it wrote the file and nobody changed it since. Other files are
skipped, with the reason:

```text
  go  ! go.work       skipped: changed by a person; --force replaces it and keeps a copy
```

`tdm generate --force` replaces such a file and keeps the old one as `<file>.tandem-bak`.

The VS Code generator is the exception to "whole files": it owns only the `folders` key of the
`.code-workspace` file. Your other keys stay, but comments are lost.
