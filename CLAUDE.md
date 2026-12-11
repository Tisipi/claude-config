# CLAUDE.md

Instructions for working on this repository (the portable Claude Code configuration). The user's global instructions live in `global/CLAUDE.md` and are linked to `~/.claude/CLAUDE.md` by `setup.sh`; they apply here too.

## This repo is public

It is pushed to GitHub and meant for general use. Before finishing any change:
- No company-, employer- or product-specific details: no company, product or project names, internal package or namespace names, hostnames, ticket IDs, or descriptions of private codebases
- Examples are generic (`Foo`, `Payment`, `Order`), never taken from a private project
- Learnings from private projects are written as plain best practice and never attributed to them ("seen in", "observed in", "reference project")
- Search the changed files for such terms before reporting the work as done

## Layout

- `global/CLAUDE.md`: the user-level instructions (keep them short, concrete, free of duplicates and contradictions)
- `rules/`: language guides as path-scoped rules (best-practice baseline, repo conventions win over the guide); each needs a `paths:` frontmatter
- `skills/`: one folder per skill (`SKILL.md` under 500 lines, specific `description`, detail in linked reference files); workflow skills that only the user triggers set `disable-model-invocation: true`. No skill may tell Claude to commit or push
- `hooks/`: the git guard hook and its tests
- `settings/`: the shared part of the user's settings (`settings.shared.json`) and the script that merges it into `~/.claude/settings.json`, with its tests
- `statusline/`: the status line script (needs `jq`; registered through the shared settings)
- `docs/`: design notes that are not yet skills or rules (drafts)
- `tests/`: tests for `setup.sh`
- `setup.sh`: links the above into `~/.claude/`; update it whenever a folder is added or moved
- `README.md`: keep structure, usage and the Sources list in sync with reality

## Working on this repo

- Verify language claims in the guides by compiling or running them, and check them against the official documentation; list consulted documentation in the README Sources
- Change `hooks/block_git_publish.py` only together with its tests: `python3 -m unittest discover -s hooks -v`
- `~/.claude/settings.json` holds personal settings and is never tracked or copied here; only `settings/settings.shared.json` (generic, shared parts) is, and `setup.sh` merges it
- Change `setup.sh` only together with `tests/test_setup.py`: `python3 -m unittest discover -s tests -v`
- Change `settings/merge_settings.py` only together with its tests: `python3 -m unittest discover -s settings -v`
