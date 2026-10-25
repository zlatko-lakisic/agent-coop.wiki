This page is for someone changing the Agent Co-op repo. It is not the guide for using the board.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/github.svg" alt="" width="28" height="28">

The repo is [github.com/zlatko-lakisic/agent-coop](https://github.com/zlatko-lakisic/agent-coop). Issues and pull requests are welcome.

## Dev setup

These commands are for contributors changing this repo. An install uses a published release file and the hash check. Do not clone, build, or run from source to install.

From a checkout, run commands as `PYTHONPATH=src python3 -m agentcoop`.

```text
PYTHONPATH=src python3 -m agentcoop version
```

Python 3.9 is the oldest version the tests run on. The program uses the standard library only.

## Tests

```text
PYTHONPATH=src:tests python3 -m unittest discover -s tests -q
python3 scripts/gen_agents_support.py --check
python3 scripts/gen_compat.py --check
python3 scripts/gen_wiki.py --check --wiki ../agent-coop.wiki
python3 scripts/check_links.py
python3 scripts/check_wiki_links.py ../agent-coop.wiki
```

`gen_compat.py` and `gen_wiki.py` rewrite generated pages. `--check` exits 1 when the committed page does not match.

## Zipapp and binaries

```text
python3 scripts/build_pyz.py
python3 scripts/smoke_test.py
```

The zipapp is `dist/agentcoop.pyz`.

Release binaries are built with PyInstaller from `.github/workflows/release.yml`. Windows builds `agentcoop.exe` and `agentcoopw.exe` (`--noconsole`), then `scripts/pack_windows_zip.py` puts them in one zip. macOS builds `agentcoop-macos-arm64` and `agentcoop-macos-x86_64`. Linux builds `agentcoop-linux-x64` and `agentcoop-linux-arm64`. Code signing is not set up.

## CI

A change under `src/`, `tests/`, `scripts/`, `.github/workflows/`, or the Python packaging files runs the full test matrix: three systems, Python 3.9 and 3.12. Documentation, images, and editor files do not.

A docs job runs on every change. It checks dashes, generated pages, relative links, the compatibility note, and the wiki note.

The check to require on `main` is `Test result`. Do not require a matrix job by itself. When the matrix is skipped, a required matrix check would wait forever.

A daily workflow checks the public wiki for drift. It does not block pull requests. The wiki is updated after the main pull request is merged.

## Releases

Zlatko tags releases himself. Do not create a tag. A tag must point at a commit that is on main. On the GitHub release page, the target is main. The release workflow runs when a tag matching `v*` is pushed. It builds the zipapp, the binaries, `SHA256SUMS`, and the GitHub release.

## The compatibility skill

Agents working in this repo follow `.cursor/skills/compatibility/SKILL.md`. A change that affects versions updates `src/agentcoop/data/compat.json`, then `python3 scripts/gen_compat.py`. The pull request body says `Wiki:` or `No wiki change:`, and `No compatibility change:` when the table does not apply. The table people read is [COMPATIBILITY.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/COMPATIBILITY.md).

## The wiki skill

The same folder has `.cursor/skills/wiki/SKILL.md`. It says when a change needs a wiki edit, which pages to open, and when to push the wiki repo. The public pages live in the wiki, not in this repo. See the skill for the steps. Generated pages are `Chat phrases` and `Command reference`. Do not edit those by hand.

## A new agent type

Add a `Tool` entry in `src/agentcoop/tools.py`. Set only what you have confirmed: whether it can drive, how it joins, hooks, headless flags, and how it keeps checking. Leave unknown fields as `todo` and write the open question in `notes`. Do not guess a path or a flag.

Then:

1. Run `python3 scripts/gen_agents_support.py` and commit `AGENTS-SUPPORT.md`.
2. Add `docs/tools/<name>.md` with the same facts.
3. If the join method needs a new template, add it under `src/agentcoop/templates/` and cover it with a test.
4. Update the wiki page for that agent, or [Planned agents](Planned-agents) if it is not ready.
5. Say what you verified, and what is still open, in the pull request.

The support page lists open questions at the bottom. Those stay questions until someone checks them.
