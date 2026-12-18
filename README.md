# mySuperpower

A personal fork of [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent.
For what Superpowers is, its brainstorm → plan → execute methodology and the full
skill list, read the **[original Superpowers README](https://github.com/obra/superpowers/blob/main/README.md)**.
Everything it describes still applies here. This README covers only what the fork changes.

## What's different

| Change | What it does | Where it lives |
|---|---|---|
| **HTML documents** | Design specs, implementation plans and implementation notes are self-contained HTML documents, styled from templates, that open offline from `file://`, instead of markdown. They're saved under `docs/mySuperpower/specs/`, `plans/` and `implementation-notes/`. | `skills/*/templates/*.html`, `overlays/brainstorming/`, `overlays/writing-plans/` |
| **Live implementation notes** | Execution keeps a running notes document current task by task: decisions the spec didn't make, changes, trade-offs. | `overlays/*/references/mysuperpower-notes.md` |
| **Review gates** | Specs and plans get a Codex review (up to three rounds), a browser preview, and an explicit owner sign-off before work moves on. | `overlays/brainstorming/additions.md`, `overlays/writing-plans/additions.md` |
| **Ablation check** | Plans name the task that needs each abstraction they add, and executors run an ablation pass before the final review: anything with one call site is replaced by the direct code. | `overlays/writing-plans/additions.md`, `overlays/*/references/mysuperpower-ablation.md` |
| **HTML plans run end to end** | `task-brief-html` extracts task briefs from HTML plans. Each plan's EXECUTOR box tells subagent-driven-development and executing-plans to use it, and when to read each fork reference. | `overlays/subagent-driven-development/scripts/task-brief-html`, `skills/writing-plans/templates/plan-doc-template.html` |
| **Executor rules** | Open every file the plan names before acting on it; watch every test the plan supplies fail before making it pass. | `overlays/executing-plans/references/mysuperpower-execution.md`, `overlays/subagent-driven-development/references/mysuperpower-dispatch.md` |
| **Name and paths** | The plugin is `my-superpower` (shown as **mySuperpower**); skills are `my-superpower:<skill>`, and documents go to `docs/mySuperpower/`. | `branding/manifest-overrides.json`, `scripts/build-mysuperpower.ps1` |
| **Versions** | `<upstream-base>+fork.<iteration>`, e.g. `7.1.0+fork.1`; the iteration resets on each upstream merge. | `scripts/bump-version.sh`, `CHANGELOG.md` |

The fork keeps every built `SKILL.md` under upstream's 20,000-byte limit, the point
past which Claude Code truncates a skill after compaction. Longer fork text goes in
`references/` files that skills read when they need them; `tests/mysuperpower/test-dist-skill-size.sh` enforces this.

## How this fork is built

Upstream's skills and hooks stay **unchanged** in the tracked source. The fork adds its own files (overlays, branding, scripts, and the HTML templates under `skills/*/templates/`) and edits only repo plumbing: version fields, `.gitattributes`, `scripts/bump-version.sh` and this README. All mySuperpower
branding and HTML behavior is applied by a build step into a generated `dist/`
directory, which the marketplace points at. This keeps upstream merges clean.

- Fork-owned content lives in `overlays/` (per-skill behavior: find/replace anchors,
  appended text, and reference files) and `branding/` (`CLAUDE.md`, manifest identity).
- `scripts/build-mysuperpower.ps1` (or `.sh`) assembles `dist/`. Every required overlay anchor
  must match, so a build failure after an upstream merge means upstream reworded
  something an overlay targets.
- `dist/` is git-ignored; build it locally before installing.

## Installing the plugin

Every harness installs the **same built plugin**; only the location of the
marketplace catalog differs. There are two repo installation options:

| Option | What it is | Best for |
|---|---|---|
| **GitHub `release` branch** | The built plugin and its marketplace catalogs sit at the root of the `release` branch — no local checkout required. | Normal use |
| **Local checkout** | Build `dist/` yourself and point the harness at this working copy. | Developing overlays / branding |

`main` (the default branch) is a pristine upstream mirror with **no** built
plugin, so every GitHub install must pin the `release` branch. The technical
name/namespace is `my-superpower` (kebab-case, required by the harnesses); it
shows as **mySuperpower** in the picker via `displayName`.

### Claude Code

From GitHub — pin the `release` branch with `#`:

```
/plugin marketplace add bill-atchison/mySuperpower#release
/plugin install my-superpower@my-superpower
```

From a local checkout — build first; the marketplace at the repo root loads the
plugin from `./dist`:

```
pwsh -NoProfile -File scripts/build-mysuperpower.ps1
/plugin marketplace add C:\Projects\GitHub\mySuperpower
/plugin install my-superpower@my-superpower
```

After rebuilding, refresh the installed copy with `/plugin marketplace update`
(or quick-test directly with `claude --plugin-dir ./dist`).

### Codex

Codex installs from the **`release` branch**, which also carries a Codex
marketplace catalog (`.agents/plugins/marketplace.json`) next to the Claude one.
Register the marketplace, then add the plugin (verified on `codex-cli 0.141.0`):

```
codex plugin marketplace add bill-atchison/mySuperpower --ref release
codex plugin add my-superpower@my-superpower
```

`codex plugin marketplace add` accepts an `owner/repo`, an HTTPS/SSH Git URL, or
a local path; `--ref release` pins the published branch. Both the marketplace
and the plugin are named `my-superpower`. Pull a newer build with
`codex plugin marketplace upgrade`.

> Codex must install from the GitHub `release` branch — the local `dist/` build
> does not contain the Codex catalog (`.agents/plugins/...`), which is emitted
> only when the `release` branch is published.

The plugin version follows `<upstream-base>+fork.<iteration>` (see `CHANGELOG.md`); a
marketplace refresh (`/plugin marketplace update`, or `codex plugin marketplace upgrade`)
pulls a new build only after the version is bumped on a release.

## Updating from upstream

`main` mirrors upstream; `mysuperpower` is the fork branch. A sync:

```
git checkout -b backup/pre-<X.Y.Z>-sync mysuperpower && git checkout mysuperpower
git fetch origin && git merge origin/mysuperpower     # pick up fork releases made elsewhere
git fetch upstream --tags
git merge upstream/main         # only the manifest version fields conflict: take upstream's
scripts/bump-version.sh --sync <X.Y.Z>                 # -> <X.Y.Z>+fork.1 (needs jq and yq)
# add a CHANGELOG.md entry
pwsh -NoProfile -File scripts/build-mysuperpower.ps1   # fails loudly on a stale overlay anchor
bash tests/mysuperpower/test-dist-skill-size.sh        # upstream growth can push a skill over
scripts/bump-version.sh --check
git commit
```

A passing build doesn't prove an overlay is still right: when upstream rewrites a skill,
reread that overlay's text against it. `README.md` and `.claude-plugin/marketplace.json`
are marked `merge=ours` in `.gitattributes`, so upstream's copies never replace the
fork's (this needs `git config merge.ours.driver true` once per clone).

## Publishing a release to GitHub

The `release` branch is generated, not hand-edited. To cut a new release after
syncing upstream and/or changing overlays:

```
pwsh -NoProfile -File scripts/publish-mysuperpower.ps1 -Push
```

This builds `dist/`, mirrors it to the root of the `release` branch (via a throwaway
worktree), stamps the plugin version into both release marketplace catalogs — Claude
Code's `.claude-plugin/marketplace.json` and Codex's `.agents/plugins/marketplace.json` —
commits, and pushes `origin/release`. The `mysuperpower` branch stays free of generated
artifacts.

## Credit

Built on [Superpowers](https://github.com/obra/superpowers) (MIT) by Jesse Vincent.
See `LICENSE`.
