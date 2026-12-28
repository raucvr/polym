# `polym` CLI

Status: **implemented as a bash CLI** in [`cli/polym`](polym).

The CLI has two jobs:

1. Install/update skills on a user's machine.
2. Help contributors maintain versions and publish skill changes back to GitHub.

---

## Command Surface

```bash
polym install [all]              # install all skills
polym install profile:<name>     # install a named profile bundle
polym install <skill-name>       # install one skill
polym install-codex [target]     # install skills into ~/.codex/skills

polym self-update                # update this repo + relink CLI only
polym update [target]            # self-update + reinstall installed skills
polym sync [target]              # alias for update
polym update-codex [target]      # self-update + reinstall Codex-installed skills
polym sync-codex [target]        # alias for update-codex

polym list                       # show available skills
polym list --installed           # show local installed versions
polym list --codex-installed     # show versions installed for Codex
polym doctor                     # check deps/env vars for installed skills
polym doctor-codex               # check deps/env vars for Codex-installed skills

polym uninstall [-y]             # remove Claude Code skills + lockfile + CLI symlink
polym uninstall-codex [-y]       # remove only the Codex-installed skills + Codex lockfile

polym new <name>                 # scaffold; auto-prefixes to polym-<name>
polym bump <name> <version>      # update SKILL.md + manifest version fields
polym publish -m "<message>"     # lint, build registry, commit, rebase, push
```

`target` for `update/sync` (and `update-codex/sync-codex`) can be:

```bash
installed          # default: refresh what is already installed
all                # install every skill in the repo
profile:sa-mvp     # install a profile
polym-meeting-summary    # install one skill
```

`install-codex all` intentionally installs every non-deprecated skill, including
experimental skills, because Codex users usually expect the full local catalog
to be discoverable. The installed Codex copy gets a small compatibility note
after `SKILL.md` frontmatter so Codex can translate Claude Code tool names to
its own command/file/sub-agent tools. The note is only written to the installed
copy; the source `SKILL.md` in this repo is never modified.

`install-codex` only writes the folders of the skills it installs (all named
`polym-*`) and the Codex lockfile. Unlike `install`, it does not run the
legacy-name cleanup, so a Codex skill of your own that happens to be called
`meeting-summary`, `im-digest`, etc. is left alone.

---

## Update Semantics

### CLI/catalog update

```bash
polym self-update
```

This runs:

```bash
git pull --ff-only
ln -sf <repo>/cli/polym ~/.local/bin/polym
```

Because the installer symlinks the CLI into `~/.local/bin`, pulling this repo updates the CLI for the next invocation.

### Skill update

```bash
polym update
```

This does:

1. `self-update`
2. Read `~/.claude/skills/.polym.lock`
3. Reinstall the already-installed skills from the updated catalog

This preserves the user's install selection. A profile install does not accidentally become "install every skill".

### Skill update for Codex

```bash
polym update-codex      # or: polym sync-codex
```

Same steps, but against `~/.codex/skills/.polym.lock`.

If that lockfile is missing or has no entries (for example, you never ran
`install-codex`), `update-codex` falls back to `install-codex all`, which
installs **every** non-deprecated skill into Codex, experimental ones included.
Run `polym install-codex profile:<name>` or `polym install-codex <skill-name>`
first if you want a smaller selection.

---

## Uninstall

```bash
polym uninstall          # Claude Code side + the CLI itself
polym uninstall-codex    # Codex side only
```

`uninstall` removes the skills listed in the Claude Code lockfile, that lockfile,
the CLI symlink (when it points at this repo) and the telemetry launchd job if
one is registered. It does not touch Codex: run `uninstall-codex` first if you
want the Codex copies gone too, because `uninstall` removes the `polym` command.

`uninstall-codex` removes the skills listed in the Codex lockfile and that
lockfile. Anything else in the Codex skills directory, the CLI symlink and the
Claude Code skills stay in place.

Both show a preview and ask for confirmation; pass `-y` to skip the prompt.
Neither removes the source repo.

---

## Contributor Publishing

Normal flow:

```bash
polym bump my-skill 0.2.0
# edit SKILL.md + CHANGELOG.md
polym publish -m "feat(my-skill): add new workflow"
```

`publish` runs:

1. `git pull --rebase --autostash`
2. `bash tools/lint.sh`
3. `bash tools/build-registry.sh`
4. `git add -A`
5. `git commit -m ...`
6. `git push`

If GitHub's registry auto-build races with the local push and only `registry.yaml` conflicts, `publish` rebuilds the registry and continues the rebase automatically.

---

## Where Things Go

| Concept | Path |
|---|---|
| Source of truth | this repo's `skills/<name>/` |
| Registry index | `registry.yaml` at repo root |
| Claude Code install dir | `~/.claude/skills/<name>/` |
| Codex install dir | `~/.codex/skills/<name>/` (`$CODEX_HOME/skills` if `CODEX_HOME` is set; `CODEX_SKILLS_DIR` overrides both) |
| Claude Code lockfile | `~/.claude/skills/.polym.lock` |
| Codex lockfile | `~/.codex/skills/.polym.lock` |
| CLI symlink | `~/.local/bin/polym` |

The lockfile records `{ name, version, installed_at, source }` per skill.
