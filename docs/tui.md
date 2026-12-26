# Terminal UI

`tdm ui` shows your spaces, their repos and their generated files on one screen. You can make,
change and delete spaces there, and see what a change would do.

![tdm ui: moving through the spaces, repos and generated files, then a preview of a go.work change](demo/tui.gif)

This is an older recording: today tandem writes no `package.json` for a single
JavaScript repo.

## Go to a space

Press `enter` on a space. `tdm ui` quits and prints its path, so this takes you there:

```sh
cd "$(tdm ui)"
```

## Keys

| Key | Does |
|---|---|
| `1` to `4`, `tab`, `shift+tab` | Pick a panel: Status, Spaces, Repos, Generated |
| `j`, `k`, arrows | Move, or scroll the output |
| `,`, `.` | Page up, page down |
| `/` | Filter the spaces by name |
| `n` | New space |
| `a`, `r` | Add or remove repos |
| `d` | Delete the space. The branches stay |
| `g` | Write the workspace files again |
| `G` | Show what `g` would change |
| `s` | Sync the main clones of the repos of the space |
| `e` | Run a command in each worktree, with `sh -c` |
| `enter` | Print the path of the space and quit |
| `?` | Help |
| `esc` | Cancel, or close the output |
| `q` | Quit |
