# Tandem design

Tandem (`tdm`) makes a **space**: one directory with a git worktree of each selected repo, all on
one branch. Workspace **generators** then write the files that connect the build systems of the
repos (go.work, Cargo [patch], pnpm workspace, Gradle includeBuild and others).

The full specifications are in `docs/spec/`:

- `docs/spec/project.md`: name, credit, locked structure, Go tooling, plugins, Makefile, Nix, CI.
- `docs/spec/generators.md`: the generator interface, each generator, state and ownership,
  commands, tests and phases.

The core space behavior (new, add, remove, delete, status, exec, path, repo sync and status,
config, always.*, hooks, worktree repair and undo steps) follows the requirements in
`docs/spec/`. The naming table in `docs/spec/project.md` defines the names. No wtg code is copied.

## Projects that inspired tandem

[wtg](https://github.com/geoffamey/wtg) inspired Tandem's use of one branch across many repos
as git worktrees, with a generated go.work. Tandem is a separate implementation.

Two other projects shaped the generators. reporoot has one integration for each build tool,
found by its build file, and writes workspace files for npm, Go, uv and VS Code. repoweave keeps
a list of the files it generated, and checks that a file is its own before it deletes it.

Tandem uses a generator for each supported build tool. Each generator finds build files and
plans workspace files. Tandem checks and applies those plans, records the files it writes,
and checks for user edits before it changes or removes them. External generators use the
same checks through the plugin protocol. The CLI and TUI share the space operations.

## Locked project structure

This tree is the only allowed layout. `internal/layout_test.go` and depguard (`.golangci.yml`)
enforce it. Change this section first, then the allowlist in the layout test, in the same PR.

```
tandem/
|-- cmd/tdm/main.go          # entry point only: calls cli.Run
|-- internal/
|   |-- layout_test.go        # locks this tree
|   |-- cli/                  # commands: flags, arguments, output
|   |-- config/               # load (koanf layers), defaults, validation
|   |-- state/                # space state, migration, wtg import
|   |-- git/                  # Runner interface, system git, testhelper/
|   |-- saga/                 # Do/Undo steps
|   |-- space/                # space operations: new, add, remove, delete, generate, status, exec
|   |-- tui/                  # lazygit-style terminal UI (tdm ui)
|   |-- ui/                   # terminal output
|   |-- version/              # Version, Commit, Date (set by -ldflags), VERSION
|   `-- gen/
|       |-- gen.go            # Generator, Member, Space, Plan
|       |-- registry.go       # Register, All, ByID
|       |-- apply.go          # ownership check, writes, links, saga steps
|       |-- generate.go       # go:generate directives, in order
|       |-- urlnorm/          # git URL normalization
|       |-- gentest/          # golden-file test harness
|       |-- all/              # zz_generated_imports.go
|       |-- external/         # plugin protocol client
|       `-- <id>/             # golang, rust, js, ts, gradle, maven, dotnet,
|           |-- <id>.go       #   cmake, meson, uv, cabal, vscode
|           |-- <id>_test.go
|           |-- doc.go        # //tandem:generator metadata
|           `-- testdata/<case>/{in,want}/
|-- tools/
|   |-- genregistry/          # go generate step 1: imports file
|   |-- gendocs/              # go generate step 2: docs, schema, template
|   `-- newgen/               # scaffolds a new generator
|-- schema/config.schema.json # generated
|-- docs/                     # user pages (site.json, *.md, brand/, demo/), generators.md
|                             # (generated), DESIGN.md, spec/, decisions/
|-- examples/plugins/         # external generators in shell and Python
|-- nix/                      # package.nix, nixos-module.nix, hm-module.nix, devshells.nix
|-- skills/                   # tandem/, tandem-setup/
|-- .claude-plugin/  .codex-plugin/
|-- .agents/plugins/      # Codex marketplace for the plugin
|-- .github/workflows/        # ci.yml, nightly.yml, flake-update.yml, release.yml
|-- .goreleaser.yaml          # release: archives, .deb, .rpm, pacman packages
|-- flake.nix  flake.lock  .envrc
|-- Makefile
|-- go.mod  go.sum  go.tool.mod  go.tool.sum
|-- .golangci.yml  .editorconfig  .gitignore
`-- LICENSE  README.md  CHANGELOG.md  AGENTS.md  CLAUDE.md -> AGENTS.md
```

Rules:

1. Only `cmd/tdm` and `tools/*` hold package main.
2. Application Go code is under `internal/`, apart from the entry point and tools. Tandem has
   no public Go API in version 1. The plugin protocol is the public extension point.
3. A generator package may import only `internal/gen`, `internal/gen/urlnorm`, the standard library
   and file-format parsers. It must not import cli, state, git, saga, space or tui, and must not
   use os/exec.
4. `internal/space` must not import `cli` or `tui`. `internal/tui` must not import `cli`. Both
   front ends call `space`, so the TUI never shells out to tdm and never copies its logic.
5. A file named `zz_generated_*.go`, `docs/generators.md` or `schema/config.schema.json` is
   generated. Do not edit it. `make quick` fails if `make generate` changes it.
6. Each generator has the same four files and the same testdata layout. `make newgen ID=<id>`
   makes them.
7. The Makefile is the only task runner.
8. AGENTS.md is the agent guide. CLAUDE.md is a symlink to it.

## Changes from the spec

| Spec | This repo | Reason |
|---|---|---|
| Generators plan for one member too (golden case "one member") | A generator writes files only when two or more members need connecting; with fewer, its files are deleted. The generator golden cases still test Plan with one member | A workspace file around one module changes how its tool works: a go.work turns on Go workspace mode, so `go tool -modfile` fails. |
| Commands print text tables | Global `--json` selects public CLI output structs; see `docs/json.md` and decision 0006 | Scripts and agents need structured results without terminal marks. |
| Go 1.26.1, `buildGoLatestModule` = Go 1.26 | `go 1.27`; nixpkgs `go_latest` is 1.27.3 | Owner: target the latest Go. |
| Tree without `space/`, `tui/` | `internal/space/`, `internal/tui/` added | The TUI and the CLI share one set of operations. |
| Open item: Rust [patch] path base | Paths relative to the space root in `<space>/.cargo/config.toml` | The rust integration script builds with them; no absolute-path fallback is needed. |
| Open item: JS install location | Run the install from the space root | The js integration script installs from the root with pnpm, npm and bun. |
| Open item: Gradle settings search | A member build with no settings file works under a root `settings.gradle.kts` (Gradle 8.14) | The gradle integration script; the warning stays for older Gradle. |
| Open item "Should detect_depth also apply to Go?" | Yes: Go finds go.mod files down to `detect_depth`; go.work gets one use line per module | A monorepo with `client/go.mod` next to `server/Cargo.toml` was a Rust member but not a Go member. |
| `subPackages = [ "cmd/tdm" ]` | `excludedPackages = [ "tools" ]` | With subPackages, checkPhase ran only the cmd/tdm tests (open item settled on the first build). |
| `generate-check`, `tidy-check` compare with HEAD | compare the tree before and after | `make check` also works on a dirty tree before a commit. |
| `make check` runs its parts in series | `quick` in series, then vet, lint, test, build with `-j4` | Project standard: the merge gate runs in parallel. |
| A later file in `$XDG_CONFIG_DIRS` overrides an earlier one | The first directory in `$XDG_CONFIG_DIRS` wins | The XDG Base Directory spec puts the most important directory first. |
| `always.files` paths and `always.repos` names not specified | A file is an absolute path or starts with `~/`, base names are unique; an unknown `always.repos` name is an error | A relative path would depend on the current directory; two files with one base name would overwrite each other; a typo must not quietly drop a repo. |
| `always.run = "<path>"` | Also a bare name on `PATH`; a relative path with `/` is an error. The hook runs in the space root (where tdm runs after a delete), with its output on stderr | A relative path would depend on the directory; stdout stays clean for scripts that read tdm output. |
| `gen.DecodeConfig[Config](s.Config)` | `gen.DecodeConfig(s.Config, defaults)` | The defaults come from `Meta().Config`, so the decoder needs them. |
| `generate.enabled`: omitted or `["none"]` | An empty list is the same as `["none"]`; `"none"` with other IDs is an error | A list that names no generator means none; "none" and an ID together have no meaning. |
| `Detect(m Member)` | `Detect(m Member, o DetectOptions)` with `Depth` (generate.detect_depth) and the `[generate.<id>]` table | Detection needs settings too: detect_depth for all, scan_depth for cmake. |
| Config layering by hand | koanf with file contents and TOML or YAML parsers | Owner: config parity with wtg. |
| wtg `config` prints the one config file | `tdm config` prints each layer that it read, lowest priority first | With layers, one file does not show what applies. |
| wtg config defaults not documented | `discovery.root_dir = "~/repos"`, `discovery.max_depth = 2`, `spaces.root_dir = "~/workspaces"`; an unknown key is an error | Values from the wtg examples; strict keys find typos. |
| `config init` in the core commands | comes with the generated template (P2) | The template is generated from the code (project spec). |
| `[[generate.custom]]` | replaced by plugins | As the project spec says. |
| Nightly integration job in ci.yml | `nightly.yml` runs `make check-full`; ci.yml runs integration only with the label; `ci-passed` gathers all jobs | Slow lanes stay out of PR runs; branch protection needs one check name. |
| CI runs every job on every event | A new push cancels the old run; drafts get no CI; a docs-only change runs `make quick` only; PRs build the Nix package on Linux only (main adds macOS); the nightly run stops when main has no commit in 25 hours | Faster feedback and fewer runner minutes. The checks depend on the files that changed. |

## TUI

`tdm ui` opens a lazygit-style view. Status, Spaces, Repos and Generated panels are on the
left. Details and the command log are on the right, with a key bar below. Use `1` to `4` or
`tab` to select a panel. Keys: `n` new, `a` add, `r` remove, `d` delete (modal confirmation with the dirty and unpushed summary), `g`
generate, `G` dry-run diff, `s` repo sync, `e` exec, `enter` prints the space path and quits (for
`tcd`), `/` filter, `?` help, `q` quit. Long operations run in the background; the view stays
responsive. Bare `tdm` prints help, so scripts do not open the TUI.
