<p align="center">
  <img alt="tandem" src="docs/assets/banner.svg" width="320">
</p>

<p align="center">
  <b>One feature branch across many repos.</b><br>
  For developers whose changes touch more than one repo: an API, a library and its client.
</p>

<p align="center">
  <a href="https://github.com/0mega24/tandem/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/0mega24/tandem/ci.yml?branch=main&style=flat-square&label=CI"></a>
  <a href="CHANGELOG.md"><img alt="status: early development" src="https://img.shields.io/badge/status-early%20development-orange?style=flat-square"></a>
  <a href="go.mod"><img alt="Go 1.27" src="https://img.shields.io/badge/Go-1.27-blue?style=flat-square"></a>
  <a href="LICENSE"><img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-green?style=flat-square"></a>
</p>

`tdm` makes a folder, called a space, with a git worktree of each repo you name, all on the same
branch. In the same step it writes the files that make your build tools use the local copies: a
`go.work` for Go, a `[patch]` table for Cargo, a workspace file for pnpm, and more. Your main
clones stay where they are.

<p align="center">
  <img alt="tdm new makes a space with three repos and a go.work, then tdm ui shows the space" src="docs/demo/tandem.gif" width="100%">
</p>

<p align="center"><sub>An older recording: today a single JavaScript repo gets no <code>package.json</code>.</sub></p>

Documentation: <https://docs.omega24.dev/tandem/>

## Install

With Nix:

```sh
nix run github:0mega24/tandem -- version   # try it
nix profile install github:0mega24/tandem  # install it
```

With Go 1.27:

```sh
go install github.com/0mega24/tandem/cmd/tdm@latest
```

There are also .deb, .rpm and pacman packages, tarballs for Linux and macOS, and NixOS and Home
Manager modules: see [Install](https://docs.omega24.dev/tandem/install/).

## First use

tandem looks for your clones under `~/repos`. `api`, `shared` and `client` stand for your repos.

```sh
tdm repo sync                          # fast-forward the default branches
tdm new my-feature api shared client   # one worktree on my-feature in each
cd "$(tdm path my-feature)"
tdm delete -d my-feature               # remove the space and the merged branches
```

`tdm delete` asks before it removes a worktree with changes or commits that are not pushed.
Files that git ignores go with their worktree without a question.

## Status

tandem is new. It works and is tested, but commands and config can still change before version
1.0. It does not run builds or install dependencies. A .NET solution groups projects; it does
not turn package references into project references.

## Configure

Settings are in `~/.config/tandem/config.toml`; `tdm config init` writes it. See
[Configure](https://docs.omega24.dev/tandem/configure/).

## Documentation

- [Your first space](https://docs.omega24.dev/tandem/quick-start/)
- [Work with spaces](https://docs.omega24.dev/tandem/spaces/)
- [Workspace files](https://docs.omega24.dev/tandem/workspace-files/)
- [Terminal UI](https://docs.omega24.dev/tandem/tui/)
- [Generators](https://docs.omega24.dev/tandem/generators/) and
  [plugins](https://docs.omega24.dev/tandem/plugins/)
- [Coding agents](https://docs.omega24.dev/tandem/agents/) and
  [JSON output](https://docs.omega24.dev/tandem/json/)
- [Move from wtg](https://docs.omega24.dev/tandem/wtg/)

## Build from source

```sh
git clone https://github.com/0mega24/tandem && cd tandem
make build && ./bin/tdm version   # enters the Nix dev shell when needed
make check                        # the merge gate: what CI runs
```

Without Nix, `make build DEV=` uses the Go on your PATH. To contribute, read
[AGENTS.md](AGENTS.md), [docs/DESIGN.md](docs/DESIGN.md) and [docs/spec/](docs/spec/).
User-visible changes go in [CHANGELOG.md](CHANGELOG.md).

## Acknowledgements

Tandem is inspired by [wtg](https://github.com/geoffamey/wtg) by Geoff Amey, which showed the idea
of one branch across many repos as git worktrees, with a generated go.work.
Tandem is a new implementation. It is not based on wtg code.

## License

MIT. See [LICENSE](LICENSE).
