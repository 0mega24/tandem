# Work with spaces

Make a space for each feature, change its repos as the work grows, and delete it when you are
done.

| Command | Does |
|---|---|
| `tdm new <space> <repo>...` | Makes a space with a worktree of each repo |
| `tdm add <space> <repo>...` | Adds repos to a space |
| `tdm remove [-d] <space> <repo>...` | Takes repos out of a space |
| `tdm delete [-d\|-D] <space>` | Removes a space |
| `tdm status [-l] [space...]` | Shows the repos of each space |
| `tdm path <space>` | Prints the folder of a space |
| `tdm exec <space> -- <cmd>` | Runs a command in each worktree |
| `tdm repo status`, `tdm repo sync` | Shows and updates the main clones |

A repo is named by its path under `discovery.root_dir` (`myorg/api`), or by its last part
(`api`) when only one repo has it.

## Branches

The branch of a space has the name of the space, with `git.branch_prefix` in front. `--branch`
gives another name. A branch that does not exist starts from the local default branch, so run
`tdm repo sync` first. A branch that exists is checked out as it is. A branch that another
worktree has checked out is an error.

`tdm new` puts the space in `spaces.root_dir/<space>`. `--path DIR` puts it elsewhere. The
folder must be empty or not exist. If a step fails, the steps before it are undone.

## See the state

```text
$ tdm status -l my-feature
my-feature  /home/me/workspaces/my-feature
  api       [my-feature]  ! 1 changed
      a.go
  shared        [my-feature]  ✓ clean  ↑1
  client        [my-feature]  ✓ clean
  web           [my-feature]  ✓ clean
  go.work       ✓ generated   (go)
  package.json  ✓ generated   (js)
```

`↑1` is one commit that origin does not have. `-l` also lists the changed files and the
generated files.

## Delete a space

`tdm delete` removes the worktrees, the links, the generated files, the folder and the record
of the space. It asks first when a worktree has changes or commits that origin does not have.
With no answer, it removes nothing.

> [!WARNING]
> If you answer yes, changes that you did not commit are lost. Files that git ignores, such as
> a `.env` or build output, go with their worktree, and `tdm` does not ask about them.

Commits stay on the branch in the main clone. Branches stay too, unless you give a flag:

| Flag | Branches |
|---|---|
| none | All stay |
| `-d` | Deletes the merged ones (`git branch -d`) |
| `-D` | Deletes all of them, merged or not (`git branch -D`): their commits can be lost |

A generated file that you changed stays. So does any other file that you put in the folder of
the space, and then the folder stays too. A new space with the same name needs that folder to
be empty.

`tdm remove` follows the same rules for single repos. It has `-d`, but no `-D`.

## Update the main clones

`tdm repo sync` fetches and fast-forwards the default branch of each clone. It skips a clone
with local changes, and a default branch that is checked out in a worktree. It does not touch
worktrees.
