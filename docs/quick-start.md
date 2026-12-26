# Your first space

A space is one folder with a git worktree of each repo you name, all on the same branch. Your
main clones stay where they are. Here you make one, work in it and remove it.

## Before you start

tandem looks for your clones under `~/repos`, up to two folder levels down. If yours are
somewhere else, write the config file and set `discovery.root_dir`:

```sh
tdm config init   # prints the path of the file
```

## Make the space

`api`, `shared` and `client` stand for your own repos.

```sh
tdm repo sync                          # fast-forward the default branch of each clone
tdm new my-feature api shared client
```

`api` and `shared` are Go modules here, and `client` is a JavaScript package:

```text
my-feature  /home/me/workspaces/my-feature
  api       ✓ worktree            [my-feature]  new branch from main
  shared    ✓ worktree            [my-feature]  new branch from main
  client    ✓ worktree            [my-feature]  new branch from main
  go        ✓ go.work             (api, shared)
  js        - nothing to connect  (client)
```

The `go.work` makes `api` use your local `shared`. There is only one JavaScript repo, so there
is nothing to connect for JavaScript.

## Work in it

```sh
cd "$(tdm path my-feature)"
tdm status -l my-feature
tdm exec my-feature -- git push -u origin my-feature
```

## Remove it

```sh
tdm delete -d my-feature   # also deletes the branches that are merged
```

If a worktree has changes, or commits that origin does not have, `tdm` lists them and asks
first. Read [what a delete removes](spaces.md#delete-a-space) before you say yes.
