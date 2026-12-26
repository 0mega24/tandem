# Move from wtg

Bring your [wtg](https://github.com/geoffamey/wtg) spaces and settings to tandem. The import
changes nothing in the worktrees and nothing in the files of wtg.

```sh
tdm import wtg --dry-run   # show what would be imported
tdm import wtg
```

It reads `WTG_CONFIG`, or `wtg/config.toml` in your config folder, and the wtg space files in
your data folder. A space or a config file that tandem already has is skipped. Settings that
tandem does not know are listed, so you can move them by hand.

A hook in `always.run` gets `TDM_*` variables, not `WTG_*`. Change your script: see
[the variables](configure.md#what-every-space-gets).
