# Changelog

mySuperpower is a personal fork of [obra/superpowers](https://github.com/obra/superpowers).

**Version scheme:** `<upstream-base>+fork.<iteration>` — the base is the upstream
superpowers release this build tracks; `fork.N` counts fork iterations since that sync,
resetting to `fork.1` on each upstream merge. Manage it with `scripts/bump-version.sh`
(`--fork-bump`, `--sync <base>`). Both Claude Code and Codex detect updates by comparing
the version **string**, so every release bumps it.

## 7.1.0+fork.1 — 2026-12-17

Merged upstream superpowers v7.1.0 (fewer brainstorming questions, quicker small fixes, safer worktree cleanup).

- **executing-plans and SDD carry no fork text in SKILL.md.** Upstream grew them to 19,928 B and 19,980 B, leaving no room under the 20,000 B limit for even a pointer. Their overlays now only ship `references/mysuperpower-*.md` and `task-brief-html`; the HTML plan template's new EXECUTOR box tells the executor to use `task-brief-html` and when to read each reference. Plans written before this release don't have the box.
- **Brainstorming overlay:** the format rules and the one-measure layout moved to `references/mysuperpower-html-design.md` (built SKILL.md was 21,043 B). The prose now follows v7.1.0: a one-file build or a change shown whole writes no document, and approving the design stated in the first message counts as the sign-off.
- **requesting-code-review overlay removed:** upstream deleted the Example block it rewrote.
- **executing-plans:** the `task-start` anchor follows upstream's new `bash ` prefix.

## 7.0.2+fork.1 — 2026-11-03

Merged upstream superpowers v7.0.2 (brainstorming question tuning, bootstrap fixes on six harnesses, SDD and executing-plans helpers that act on the current repository and take `-C DIR`).

- **Executing-plans and SDD overlays:** realigned to upstream's reworded helper lines and its "by its absolute path" rule, including the fork's `references/mysuperpower-*.md`.
- **`task-brief-html`:** accepts `-C DIR`, matching upstream's `task-brief`; its test now stages upstream's new `sdd-repo` helper.
- **SDD size:** upstream's SKILL.md grew, so the fork's inline text was cut to stay under the 20,000-byte limit. The per-task `task-brief-html` mention is gone; `references/mysuperpower-html-plans.md` still covers it.
- **Brainstorming overlay:** when your human partner approves the short design in the first message, that approval counts as the owner sign-off; the document is still written and opened.

## 7.0.1+fork.2 — 2026-10-21

- **executing-plans and subagent-driven-development fit upstream's 20000-byte skill
  limit again.** 7.0.1 added `tests/skill-size`; the source passed, but the overlays
  appended to `SKILL.md` at build time (built SDD was 28545 B, executing-plans 24351 B).
  Following upstream's own 7.0.1 pattern, each overlay's additions moved verbatim into
  overlay-supplied `references/mysuperpower-*.md` files (notes, HTML plans, dispatch
  rules or execution rules, ablation), and `additions.md` became a short block naming
  which file to read at which moment. Built sizes: SDD 19891 B, executing-plans 18886 B.
- **New `tests/mysuperpower/test-dist-skill-size.sh`** runs the same limit against
  `dist/skills`. SDD has about 100 bytes of headroom (upstream's own file is 19506 B), so
  an upstream release that grows it will fail this check first.

## 7.0.1+fork.1 — 2026-10-21

- **Synced to upstream superpowers 7.0.1** (from base 7.0.0):
  - **Brainstorming retuned.** Look before you ask; the first message echoes the
    request back; approaches are laid out in a message of their own before any write-up.
    Sizing is now small change (a short design doc) or project (the full written design),
    and every design doc carries an **Approaches** part.
  - **Skills that better survive compaction.** subagent-driven-development and
    writing-skills move detail into `references/` (SDD gains a resume-based fix loop
    with a five-round breaker); the Example Workflow sections in executing-plans and SDD
    are gone.
  - Contribution templates, a `tests/skill-size` check, and small fixes.
- **Brainstorming overlay realigned.** HTML output now covers every design doc, short
  or full; the content list adds approaches; the builder check and Codex review gates
  are project-only, matching upstream's builder check. `design-doc-template.html` lists
  the Approaches section.
- **executing-plans / SDD overlays:** dropped the six replacements that rewrote the deleted
  Example Workflow blocks. The HTML-plan anchors on the live instructions are unchanged.
- The Antigravity manifest keeps upstream branding, as it did in 7.0.0+fork.1.

## 7.0.0+fork.1 — 2026-10-18

- **Synced to upstream superpowers 7.0.0** (from base 6.4.2). One upstream release
  commit:
  - **Brainstorming rebuilt.** It draws out what you want and plays it back before
    proposing anything, then sizes the work (quick task / small change in chat /
    project with a written design). A **builder check** subagent
    (`builder-check-prompt.md`) replaces `spec-document-reviewer-prompt.md`.
  - **Antigravity Marketplace manifest** (`.antigravity-plugin/plugin.json`, now one of
    the manifests `bump-version.sh` manages); Windows `run-hook.cmd` and SessionStart
    hook fixes; smaller fixes in `sdd-workspace`, `task-done`, requesting-code-review,
    systematic-debugging, and Hermes.
- **Brainstorming overlay realigned to the rebuild.** `overlays/brainstorming/additions.md`
  now scopes the HTML output to "a project with a written design" (replacing the old
  architectural-path / bounded-task wording), lists upstream's new document contents
  (intent and why; goals, non-goals, anti-goals; constraints; decided how; left to the
  builder), and puts the builder check first in the gates, ahead of Codex review,
  browser preview, and sign-off. `templates/design-doc-template.html` lists the same
  sections. The optional title anchor now matches upstream's bare `# Brainstorming`.

## 6.4.2+fork.1 — 2026-09-27

- **Synced to upstream superpowers 6.4.2** (from base 6.4.1). One upstream release
  commit, all of it in `writing-plans`:
  - **Leaner plans.** A step now carries only what makes it unambiguous — for a code
    step that is the exact signature, file, and spec-pinned values, not the body; the
    engineer writes the body. "Bite-Sized Task Granularity" becomes "Step Granularity"
    (a checkable result, not a 2-5 minute clock), "No Placeholders" becomes "What a Step
    Contains", and self-review gains item 5, **Proportion** — a plan several times
    longer than its spec is a transcript of the program.
  - `skills/writing-plans/plan-document-reviewer-prompt.md` is gone (the subagent
    fallback for Codex review); the root `CLAUDE.md` pointer file is gone too, since
    `AGENTS.md` is canonical. The fork's shipped `CLAUDE.md` comes from
    `branding/CLAUDE.md` at build time, so the plugin is unaffected.
- **Fork overlays unchanged** — both `writing-plans` anchors still match, and the HTML
  additions are independent of the reworded sections.
  - The ablation item in `overlays/writing-plans/additions.md` is renumbered **6** and
    now says "after the items above": upstream's self-review has grown to five items, so
    the fork's hard-coded "item 4" collided with upstream's *Review Focus*.

## 6.4.1+fork.1 — 2026-09-21

- **Synced to upstream superpowers 6.4.1** (from base 6.3.0). Merged 1 upstream release
  commit (80 files). Notable upstream changes now in the fork:
  - **`executing-plans` rewritten as native inline execution** — the executor works the
    plan itself with the same workspace and ledger as SDD, taking each task with
    `scripts/task-start` (brief + BASE in one call) and closing it with
    `scripts/task-done` (runs the tests, ledgers the result only on green), then one
    fresh whole-branch review. `writing-plans` offers *Subagent-driven* or *Native*.
  - **Plans carry a `Review Focus` section** — the five uncovered input classes most
    likely to bite; the final reviewer checks each.
  - **Brainstorming writes back its understanding** before designing, and the HARD-GATE
    now names each path's prerequisite approvals.
  - **New `diagnosing-superpowers` skill** (15 skills total), plus Muse harness
    manifests (`.muse-plugin/`) and OpenCode 2.0 support.
  - **SDD script calls are prefixed `bash `** (Windows hook dispatch fix), and
    `sdd-workspace` records a `plan-path` marker so same-basename plans no longer share
    a workspace.
- **Fork overlays re-anchored to the new upstream text**; nothing under `skills/` changes.
  - `subagent-driven-development`: the `task-brief` anchor now matches upstream's
    `bash scripts/task-brief` and the fork's `task-brief-html` mentions carry the same
    prefix. `task-brief-html` invokes `sdd-workspace` via `${BASH:-bash}` as upstream
    `task-brief` now does (#2040).
  - `executing-plans`: upstream's `task-start` wraps the markdown `task-brief`, so an
    HTML plan routes to `bash ../subagent-driven-development/scripts/task-brief-html
    PLAN_FILE N && git rev-parse HEAD` (same brief path, same BASE; `task-done` needs no
    change). The worked example runs on an `.html` plan. The live-notes additions drop
    the old checkpoint language: rulings and final-review fixes become cards, and the
    ablation pass moves to before the final review — matching SDD — so the reviewer sees
    the ablated branch.
  - Unbranded manifests (devin, hermes, kimi, muse) keep upstream's `superpowers` name,
    as before.

## 6.3.0+fork.4 — 2026-09-15

- **Ablation pass in plans and implementation.** YAGNI was a value the skills stated;
  it is now a step they run. Each pass asks the same question once, at the end: for
  every abstraction introduced, replace it with the direct thing and name what fails.
  "Remove" means replacing indirection, never deleting behavior: inline the single-use
  helper, call the one implementation, write the never-changing value.
  - `writing-plans` gains Self-Review item 4: name the task that needs each helper,
    interface, base class, config knob, wrapper or layer; none needs it, cut it from the
    plan and show the direct code instead.
  - `executing-plans` runs the pass after all tasks are verified and before
    finishing-a-development-branch: replace, run the suite, name the failure, restore or
    commit, record each removal and each restore in the implementation notes.
  - `subagent-driven-development` runs the same pass in the controller once every
    ledger line reads `complete` (parked completions included) and before
    `scripts/review-package`, committing removals so the final reviewer sees the ablated
    branch; each becomes a decision card and a `Ruling:` line.
  - Shipped through the overlays only; nothing under `skills/` changes. Spec, plan and
    live implementation notes are under `docs/mySuperpower/`.

## 6.3.0+fork.3 — 2026-09-11

- **Spec, plan and execution guidance folded into the overlays.** The rules that lived
  in a per-project `specs-and-plans.md` now ship with the skills, so every repo using the
  fork gets them without a local copy.
  - `brainstorming` and `writing-plans` gain Format rules (one self-contained `.html`,
    inline style, no CDN, renders offline; keep the markdown structure of problem,
    design or task breakdown, risk assessment, verification, self-review; new documents
    only) and an ordered gate list. The spec now STOPs for owner sign-off after its Codex
    review and browser preview instead of auto-proceeding to the plan; the plan gains its
    own Codex review loop (≤3 rounds) before the browser preview that is the last gate
    before coding. `writing-plans` also states the implementation kickoff prompt and the
    notes filename rule (do not repeat "implementation-notes" in the filename).
  - **One reading measure in the templates.** Both HTML templates capped body text far
    short of their full-width blocks (a ~70ch paragraph inside a 1040px wrap), so the
    right edge of every generated document varied by hundreds of pixels. The wrap is now
    880px and `main p/ul/ol` sit at 84ch, measured at 825px vs 880px for tables and code
    at a 1254px viewport, with a 105-character code line fitting without scroll. The
    overlays tell `frontend-design` not to narrow the measure and give the two sign-off
    greps (last-wins `grid-template-columns`, widest `<pre>` line).
  - `executing-plans` and `subagent-driven-development` gain the execution rules: open
    every file the plan names before acting on it, watch a supplied test fail before
    recording a pass, and record every plan-vs-repo mismatch in the notes rather than
    working around it. The SDD controller carries the two rules into each implementer
    dispatch, since overlays cannot reach the implementer prompt template.

## 6.3.0+fork.2 — 2026-08-30

- **HTML task briefs for subagent-driven-development.** The fork's `writing-plans` skill
  emits plans as self-contained HTML, but upstream's `task-brief` selects a task with awk
  on a markdown heading — it matched nothing in a fork plan, wrote a zero-byte file and
  exited 3, a hard stop before the first implementer was ever dispatched. A new fork-owned
  `scripts/task-brief-html` reads them properly. Upstream's `task-brief`, `sdd-workspace`
  and `review-package` are untouched.
  - Same argument order, same default output location and same exit codes as upstream, so
    the controller's only branch is on the plan's file extension.
  - Selection keys on structure: the Nth `<section class="task">`, cross-checked against
    its first heading, with a heading-only fallback for plans that have no task sections.
    Task identity in fork plans is **positional** — the 2026-05-25 plan numbers no heading
    at all — so position governs, a heading that disagrees is a hard error rather than a
    guess, and an out-of-range task never falls through to the heading search.
  - Entities are decoded, so an implementer receives `<meta>` rather than `&lt;meta&gt;`.
    `&amp;` is decoded last, so a double-escaped `&amp;lt;` stays `&lt;`.
  - Code fences are sized to outrun the longest backtick run in the payload. Plan code
    blocks really do contain their own fences; a fixed ``` wrapper would be closed by the
    first inner one, silently demoting the rest of the requirements to prose.
  - Every failure between the temp file and the rename runs through one cleanup point, so
    a failed extraction never leaves a previously good brief looking current. A caller's
    explicit `OUTFILE` is never deleted.
  - `--plan` renders the whole plan body for setup — not a summary, because the pre-flight
    conflict scan needs every task's full text.
- **Overlays can ship files.** `overlay.json` gains a third verb beside `replaces` and
  `append`: `files: [{ from, to, exec }]`, copying a fork-owned file into
  `dist/skills/<skill>/`. Every schema rule fails the build loudly and names the offending
  entry — an unvalidated copy step is a file-write primitive pointed at the build output.
  The build then asserts every declared file actually landed.
- **Publish maps fork-owned executables to their published paths.** A fork file's source
  lives under `overlays/`, which is excluded from `dist/`, so the index-derived chmod list
  missed it entirely and it published `100644` — the same "Permission denied" failure
  6.2.0+fork.2 fixed, arriving through a new door. The executable bit is now *declared*
  (`exec: true`) rather than sniffed, so a source committed `100644` by accident fails the
  release instead of shipping a broken plugin.
- **Extensionless skill scripts are pinned to LF.** `*.sh` never reached them, so their
  released blobs were LF only because `core.autocrlf` happened to normalize them inside the
  publish worktree. A publishing machine with `core.autocrlf=false` would have shipped a
  CR-terminated shebang.
- **Two stale markdown call sites migrated.** The rebrand cascade rewrites
  `docs/superpowers/` to `docs/mySuperpower/` and never touches the extension, so upstream's
  examples shipped with fork paths and markdown suffixes — a path shape that cannot exist
  in this fork. Fixed in the SDD worked example and the `requesting-code-review` dispatch
  example, with a build-time assertion that scans the whole built tree for the next one.

## 6.3.0+fork.1 — 2026-08-28

- **Synced to upstream superpowers 6.3.0** (from base 6.2.0). Merged 2 upstream commits
  (40 files). Notable upstream changes now in the fork:
  - **Brainstorming scales its ceremony** — requests are classified as *spike*, *bounded*,
    or *architectural*; only the architectural path writes a spec and hands off to
    writing-plans. Every path still stops for an explicit approval before implementation.
  - **SDD circuit-breaker and cost fixes** — controllers rule on non-catastrophic plan
    conflicts instead of stalling, the pre-dispatch conflict scan records its checks in the
    ledger, small same-shape tasks batch into one dispatch, and implementers/reviewers may
    no longer spawn their own subagents.
  - **Plans carry a `Spec:` pointer** so SDD resolves plan conflicts against the design.
  - **`finishing-a-development-branch` no longer force-removes worktrees** holding
    uncommitted work — it stops, names the files, and asks.
  - **New harness manifests** — `.devin-plugin/plugin.json` and `.hermes-plugin/`
    (`plugin.yaml` + `__init__.py`), both registered in `.version-bump.json`.
  - **Codex** — event-driven subagent waits, explicit model/effort pinning on spawn.
  - Fixes: `writing-skills/render-graphs.js` works on Windows; Copilot CLI backgrounding
    guidance corrected.
- **Merge conflicts resolved.** The version field in all nine declared manifests (resolved to
  the fork scheme), `.gitignore` (fork's `/dist/` + `/.baseline-skills/` kept alongside
  upstream's Python ignores), and `scripts/bump-version.sh` — where upstream's YAML manifest
  support (`read_manifest_field`/`write_manifest_field`, `preflight_manifests`, yq) met the
  fork's `get_current_version` helper. `get_current_version` now reads through
  `read_manifest_field`, so `--check`/`--audit`/`--fork-bump`/`--sync` see the Hermes YAML
  manifest too.
- **`declared_files()` strips CR** from Windows jq's CRLF output. A trailing CR on every
  field name was harmless to jq (which treats CR as whitespace) but broke yq's `strenv()`
  lookup outright — `--check` failed with `Error: no matches found` on the first YAML
  manifest. `scripts/bump-version.sh` now requires **yq** in addition to jq.
- **Brainstorming overlay scoped to the architectural path.** The HTML-spec instructions and
  the two gates (Codex review, browser acceptance) now say explicitly that they apply only
  where upstream writes a spec; spike and bounded work stays in chat. Both required overlay
  anchors survived the upstream rewrite, and the plan template's `Spec` meta-card row
  already satisfies upstream's new "spec travels with the plan" rule — no other fork edits
  were needed.
- **Cut with the 6.2.0+fork.2 publish fix in place** — the release branch is republished
  with the executable bits re-asserted from the source index (see the entry below).

## 6.2.0+fork.2 — 2026-08-12

- **Fixed: published releases lost the executable bit**, so hooks and skill scripts in the
  installed plugin failed with `Permission denied` (exit 126) on macOS and Linux:

  ```
  sh: .../my-superpower/6.0.3-fork.3/hooks/run-hook.cmd: Permission denied
  ```

  The source tree was always correct (`hooks/run-hook.cmd` is committed `100755`) — the bit
  was lost at publish time. Windows has no Unix permission bit, so a release cut from
  Windows stages every freshly copied file as `100644`. Every release commit back to
  2026-06-19 shows `100644`; the same publish run on macOS produces `100755`.

  `scripts/publish-mysuperpower.ps1` now re-asserts the mode from the source index via
  `git update-index --chmod=+x` before committing the release. `git ls-files -s` reads the
  index rather than the filesystem, so it reports the committed `100755` on every platform.
  The file list is derived, not hardcoded, so a new upstream executable is covered with no
  further change to the script.

  This restored `+x` on 18 published paths — 9 files across the root (Claude) and
  `plugins/my-superpower/` (Codex) copies: both hooks plus `start-server.sh`,
  `stop-server.sh`, `review-package`, `sdd-workspace`, `task-brief`, `find-polluter.sh`
  and `render-graphs.js`.

- No upstream files were changed; the fix is confined to the fork's publish script, so
  upstream merges remain clean.

## 6.2.0+fork.1 — 2026-07-27

- **Synced to upstream superpowers 6.2.0** (from base 6.0.3). Merged 70 upstream commits;
  the only conflicts were the version fields in the seven declared manifests, resolved to
  the fork scheme. Notable upstream changes now in the fork:
  - **SDD lifecycle restructure** — plan-scoped durable workspace (`.superpowers/sdd/<plan>`),
    resume-based fix loop with a five-round breaker, a scoped re-review prompt, and a
    rationalization table in `subagent-driven-development`.
  - **Skills compression sweep** across `brainstorming`, `writing-plans`,
    `verification-before-completion`, `systematic-debugging`, `receiving-code-review`,
    `dispatching-parallel-agents`, and others.
  - **Windows SessionStart fix** — the hook is dispatched via Git Bash (`run-hook.cmd`,
    `shell: bash`), removing the PowerShell/CMD fallback hazards.
  - **Codex packaging** — `scripts/package-codex-plugin.sh` and the `.agents/plugins`
    marketplace manifest; the standalone `hooks/session-start-codex` /
    `hooks/hooks-codex.json` were removed upstream in favor of hook autodiscovery.
- **Fork customizations carried through cleanly.** All four HTML overlays (`brainstorming`,
  `writing-plans`, `executing-plans`, `subagent-driven-development`) still apply — every
  required build anchor survived the compression sweep, so no overlay edits were needed.
  The HTML templates, branding, and repo-root-anchored `docs/mySuperpower/` output paths
  are unchanged. The live implementation-notes overlays remain coherent with the new
  plan-scoped ledger, which they treat as the source of truth for the status table.

## 6.0.3+fork.4 — 2026-07-17

- **Unified Implementation Log in the notes template.** The implementation-notes template
  (both the `subagent-driven-development` and `executing-plans` copies) replaces the
  separate "Decisions & Deviations" section with a single **Implementation Log · By Task**:
  per-task `h3.tglabel` group headings, `dd-card` decision cards, and new `.cc`
  before→after code-change cards (dark `pre` blocks with red/green diff borders), appended
  at a `TASK_LOG` comment marker so each task's rationale and code stay co-located. Both
  overlays now instruct the controller/agent to append the full task group — heading,
  decision cards, and one code card per applied change. Structure proven live on the
  DTPOS-325 run (the two-section layout had to be restructured mid-session; the unified
  log then carried a full 5-task run to completion).

## 6.0.3+fork.3 — 2026-07-03

- **Repo-root-anchored doc paths.** The `brainstorming`, `writing-plans`, `executing-plans`,
  and `subagent-driven-development` overlays now anchor their `docs/mySuperpower/...` output
  paths to `$(git rev-parse --show-toplevel)` instead of a bare relative path, so specs,
  plans, and implementation notes always land at the repo root even if the agent's cwd has
  drifted mid-task.
- **Publish script cleanup.** Removed a stale hardcoded `Co-Authored-By: Oz <oz-agent@warp.dev>`
  trailer from `scripts/publish-mysuperpower.ps1` that misattributed every release commit.

## 6.0.3+fork.2 — 2026-06-21

- **Live implementation-notes.** The `subagent-driven-development` and `executing-plans`
  overlays now drive the implementation-notes HTML as a live document: created and opened
  in the browser at execution start, updated as tasks run, finalized (auto-refresh
  stripped) at the end. The template is reused unchanged. (PR #2)
- **Fork version scheme.** Adopted `<upstream-base>+fork.<iteration>`. `bump-version.sh`
  gains `--fork-bump` and `--sync <base>`; the README/CLAUDE docs describe the scheme and
  the upstream-merge re-assert step.

## 6.0.3+fork.1 — prior fork work (recorded retroactively)

- **Release-branch distribution + Codex support.** Added the `release`-branch publish
  pipeline (`scripts/publish-mysuperpower.ps1`) serving a GitHub-hosted marketplace, with
  a Codex catalog (`.agents/plugins/marketplace.json`) and the plugin in a subdirectory so
  `codex plugin add` resolves it.
- **Install docs.** README install options for Claude Code and Codex from the `release`
  branch.

## 6.0.3 — upstream base

- Tracks upstream superpowers `6.0.3`. The HTML-native fork conversion (4 workflow skills
  emit self-contained HTML; `my-superpower:` namespace; per-harness manifests) predates
  this changelog.
