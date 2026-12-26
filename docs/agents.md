# Coding agents and scripts

Two skills teach coding agents to use tandem: `tandem` (work in a space) and `tandem-setup`
(install and configure tandem).

## Claude Code

```sh
claude plugin marketplace add 0mega24/tandem
claude plugin install tandem@tandem
```

## Codex

```sh
codex plugin marketplace add 0mega24/tandem
codex plugin add tandem@tandem
```

## Scripts

Add `--json` to get the result of a command as one JSON object:

```sh
tdm --json status my-feature
```

`exec` and `ui` do not support it. The keys of each command are in [JSON output](json.md).
