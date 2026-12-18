# Mergatron preferences for ZKC19940412/atomate2-mergatron

Made by `setup.sh` in mergatron at commit `e8fa65b`.

Keep this file in the repository's `.github/`, with the other mergatron
files. When mergatron changes, it makes new files from these
preferences instead of asking again. In mergatron, either:

- ask your agent: "Read CUSTOMIZE.md and update the mergatron files for
  ZKC19940412/atomate2-mergatron from its MY_PREFERENCES.md", or
- run `./setup.sh --preferences path/to/MY_PREFERENCES.md`. This reuses
  the setup options, but not the customizations: make those again from
  the list below.

## Setup options

`setup.sh --preferences` reads this block. Each line is a `setup.sh`
option without its `--`, then `=` and a value. `maintainer` repeats,
escalation contact first. Edit a line to change what the next run uses.

```text
repo = ZKC19940412/atomate2-mergatron
mode = normal
maintainer = @ZKC19940412
cron = never
max-prs = 1
mentions = on
autofix = on
pip-tools = no
allow-no-ci = no
autofix-retries = 1
ci-workflow = testing
scan-cron = weekly
max-issues = 3
```

## Files

What this setup made, in the repository's `.github/`. Copying newer files
over these doesn't remove the ones an update no longer makes, so
`setup.sh --preferences` lists those for you to delete.

- `mergatron_rules.md`
- `mergatron.conf`
- `mergatron_lib.sh`
- `mergatron_git.sh`
- `mergatron_comment.sh`
- `mergatron_label.sh`
- `workflows/mergatron.yml`
- `mergatron_guard.sh`
- `mergatron_autofix_rules.md`
- `mergatron_autofix_publish.sh`
- `workflows/mergatron_autofix.yml`
- `MY_PREFERENCES.md`

## Customizations

Beyond the setup options: your answers, in your exact words, and what an
agent following `CUSTOMIZE.md` changed in these files to carry them out.
An update makes the changes again. `setup.sh` only carries this section
over.

Nothing recorded yet.
