# Configure

Set where your clones and spaces are, how branches are named, and what each new space gets.

```sh
tdm config init   # write the user config file, with every setting as a comment
tdm config        # print each config file that tdm reads
tdm config path   # print the path of the user file
```

## Settings

```toml title="~/.config/tandem/config.toml"
[discovery]
root_dir = "~/repos"       # where the main clones are
max_depth = 2              # folder levels below root_dir that hold repos

[spaces]
root_dir = "~/workspaces"  # a space is <root_dir>/<name>

[git]
branch_prefix = ""         # the branch of a space is <branch_prefix><name>

[always]                   # what every new space gets
repos = []
files = []
secrets = []
run = ""

[generate]
# enabled = ["go", "rust"] # not set: the generators marked "on"; ["none"]: none
detect_depth = 0           # folder levels below a worktree root to search for manifests
plugin_dirs = []           # searched for plugins before the other places
```

The options of one generator go in `[generate.<id>]`: see [generators](generators.md).

`tdm config init` adds a `#:schema` line for
[schema/config.schema.json](../schema/config.schema.json), so editors with Taplo complete the
keys. Unknown keys are errors.

## What every space gets

| Key | What `tdm new` does with it |
|---|---|
| `repos` | Links the main clone of each repo into the space. No worktree and no branch, so an edit there is an edit of the main clone |
| `files` | Copies each file into the folder of the space. Give an absolute path or one that starts with `~/` |
| `secrets` | Copies files such as `.env` from each main clone into its worktree. The path is relative to the repo |
| `run` | Runs this program after `new`, `add`, `remove` and `delete` |

`tdm add` copies the secrets too. A linked repo that you `add` to a space gets a worktree.

The program in `run` gets these variables. The lists have one entry per line.

| Variable | Value |
|---|---|
| `TDM_SPACE_EVENT` | `create`, `add`, `remove` or `delete` |
| `TDM_SPACE_NAME`, `TDM_SPACE_ROOT`, `TDM_SPACE_BRANCH` | The space |
| `TDM_REPOS`, `TDM_REPO_PATHS` | Its repos and their paths |
| `TDM_EVENT_REPOS` | The repos that the command added or removed |
| `TDM_GENERATED_FILES` | The generated files, relative to the space |

A failed program gives a warning. The command is not undone.

## Which file wins

A later one overrides an earlier one:

1. The built-in defaults.
2. `tandem/config.toml` in each `$XDG_CONFIG_DIRS` folder (default `/etc/xdg`). The first
   folder in the list wins.
3. `$XDG_CONFIG_HOME/tandem/config.toml` (default `~/.config`).
4. The file in `TDM_CONFIG`, or `--config`. `--config` wins.

A `config.yaml` works too, where there is no `config.toml`.
