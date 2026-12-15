# StageKit: read this first

## Where the full rules are

This file holds only what every change needs. The detailed rules, gotchas and feature notes that used to be here were moved word for word to [`docs/agents/`](docs/agents/README.md) on 2026-12-15; they still apply. **Before you change a feature, search `docs/agents/` for the feature, file or function you are touching and read what it says.** New detailed rules go there too, as numbered rules in `docs/agents/rules/` with a line in [the index](docs/agents/README.md); keep this file under 16,000 characters (CI checks it, `docs/REPOSITORY_STANDARDS.md` section 5).

## Standing release rules

Follow the [shared release standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md#standing-release-rules) for every release. Where this app ships on Windows, build, validate, sign as required, publish, and verify its Windows release before starting the related README, tour, screenshots, or demo. Required release metadata stays in the release path. For apps without a Windows deliverable, ship the primary deliverable first.

Reduce runner wait, reuse only matching verified results, cache pinned dependencies and compiler outputs where safe, and run independent work in parallel. Aim for 5–8 minutes from release start to verified publication where feasible, without skipping required tests, signing, or platform checks.

StageKit is a plugin for OBS Studio (C++17, libobs, Qt 6 for the dock). It adds filters
and one source that replace hand-built chains of Move filters, source clones and nested scenes.

Read `DEVELOPMENT_HANDOFF.md` next for the current state, then
[docs/REPOSITORY_STANDARDS.md](docs/REPOSITORY_STANDARDS.md), the shared standard that is identical in
every TechSavage1989 app repository. Change that file only to change the standard everywhere.

## What StageKit is not

It is an OBS plugin, not a standalone desktop app: it has no window or executable of its own. It
does have an updater, because the owner asked for one (2026-11-14: "can you build an automatic
updater? ... or build into the obs plugin an updater feature?"): a notice in the dock and a one-press
install, in `src/update/`. The shared standard's download bar and install dialog are not built; the
notice and the confirmation are what there is. This is recorded in the handoff.

## Build and test

Linux (needs `libobs-dev`, `qt6-base-dev`, `obs-studio`, `xvfb`, Python Pillow):

```bash
tests/run-tests.sh
```

That configures `build-tests/` with warnings as errors, builds the plugin and both test programs, runs
them under Xvfb and writes contact sheets. Every check must print `ALL PASSED`.

Windows and macOS are built only by GitHub Actions (`.github/workflows/build-project.yaml`); the
artifacts are on each run. `buildspec.json` pins the OBS version they build against (31.1.1).

Before pushing, the template's CI requires:

```bash
clang-format --dry-run --Werror $(git ls-files 'src/*.cpp' 'src/*.hpp' 'tests/*.cpp')
```

```bash
gersemi --check CMakeLists.txt tests/CMakeLists.txt
```

```bash
bash scripts/check-root.sh
```

Use clang-format 19 (`pip install clang-format==19.1.7`) and `pip install gersemi`.

## Conventions

- Release notes (`docs/releases/<version>.md`): line 1 `# StageKit <version>`, line 3 **a one-line
  summary** (required: the dock's Update list shows it), then `## New`, `## Changed`, `## Fixed`,
  `## Good to know`, each bullet starting `- **Short bold lead.**`. The updater lists the bold leads
  of the first three.
- Persisted enum values in settings are append-only.
- Every user-visible string goes in `data/locale/en-US.ini`; wording is plain and describes what the
  user sees, not the mechanism.
- New features get a headless test section and, where they draw, a contact sheet for the README.
- Update `docs/USER_GUIDE.md` (and `README.md` when a headline feature, requirement or install step
  changes) in the same pull request when behaviour or settings change, and regenerate the
  affected images in `docs/images/`. The README stays a short front page (shared standard, section 1);
  detail goes in the guide, whose image paths are `images/...` and links to root files `../...`.

## Branches and pull requests

- **Quick core checks gate releases; the full suite runs nightly** (the owner, 2026-12-06: "quicker
  releases with less tests overall ... starting now"). This supersedes older statements in this file
  that a Windows frontend run, a performance comparison or the full suite must pass before a merge or
  release. Gate a merge or beta only on: the builds in `pr-pull.yaml` (Windows, macOS, Linux, Stream
  Deck), formatting, repository checks and `core-checks.yml` (scalar checks, OBS launched with
  StageKit and its main features driven by `tests/check-replacement-frontend.sh`, the Stream Deck
  pages), plus any single test section that covers what the change touched. The rest (collection
  renders, camera and ambient fixtures, the frozen-baseline performance comparison, the Windows
  portable-OBS frontend and `tests/run-tests.sh`) runs in `nightly-tests.yml` at 09:00 UTC, or by
  hand through workflow_dispatch. A nightly failure is fixed in a follow-up; it does not hold a
  release already out.
- The owner's standing priority, given 2026-11-23, is Windows first. Prioritize the Windows build,
  OBS frontend checks, installer verification and publication. The Windows and general repository,
  formatting and companion checks must pass on the exact release head. Do not delay that Windows
  release for macOS/Linux build checks or Linux-only benchmarks; handle those platforms after the
  Windows files are public. A shared defect that affects Windows still blocks its release. This
  direction supersedes older statements that all platforms must finish before a Windows beta.
  The existing publisher already publishes Windows assets first and adds the other platforms later.
- Never commit to `main`. One focused change per pull request, on a branch named `feat/`, `fix/`,
  `docs/`, `chore/` or `release/`.
- `.github/workflows/delete-merged-branches.yml` removes merged branches on every push to `main`
  (and on manual runs with a dry-run option). It deletes a branch only when its pull request was merged
  at the branch's current commit, or when `main` contains all of its commits and its last commit is over
  a day old. It never touches `main`, protected branches, or branches with an open pull request, and it
  lists kept branches with unique commits in the run summary.
- `.github/workflows/repo-checks.yaml` runs `scripts/check-root.sh`.
- For StageKit changes the owner wants released as a beta, their release instruction covers marking
  the pull request ready, merging after its checks pass and publishing through the release workflow.
  Proceed without a second approval and notify the owner when the Windows update is available.
  Follow any explicit hold. Stable releases and changes to repository access require separate approval.
- Standing approval, given 2026-11-12, for the scene-collection rebuild only: merge each change once
  its checks pass and publish it as the next pre-release without asking, then tell the owner it is
  live. It does not cover a stable (non-beta) release, changes to repository visibility or access, or
  work unrelated to the rebuild. See the handoff's task history.
- AI coding sessions cannot push tags or create, edit or publish releases here; the platform refuses
  them. Releases are published by `.github/workflows/push.yaml` when a new `docs/releases/<version>.md`
  reaches `main` (steps in the handoff). The release appears as soon as the Windows files are built
  and the macOS and Linux files are added after; tell the owner at that first moment. Never ask the
  owner to create tags by hand.
- **Several AI sessions may work and release at the same time** (the owner, 2026-11-17: "i ... don't
  mind having multiple working in tandem if it can allow faster work and not cause issues"). Name
  release notes `0.1.0-betaNEXT.md` while working; number them only just before pushing, from
  `git fetch origin` and the highest `docs/releases/` on `origin/main` plus one, and check again
  right before the merge. If another session took the number, rebase, renumber and keep both
  handoff sections. Never merge a branch whose notes are not the newest number on `main`, and
  never force-push or rewrite another session's branch.

## Talking to the owner

Routine progress is plain, short text. Two markers are reserved and go at the top of a message in bold:

- `⚠️ ACTION NEEDED:` when the owner must decide, approve, supply something, or check something on
  their own machine. Say exactly what to do, where, what to report back and what is blocked. One
  request per line. Repeat an unanswered request in the next update.
- `🚀 PUBLISHED:` when a release is live and its assets are verified, followed by the link and a
  one-line summary.

Use them nowhere else. End every message with a short status: what is done, what is still running, and
what the owner needs to do, if anything.

## Cloud agent handoffs

For Claude Code and Codex Cloud, follow the [shared handoff standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md). Record approved project scope in the issue or draft PR before editing. Push small, reviewed checkpoints during the work and before long builds; include actual test results, blockers, and the next step. Have one writer per task branch, and preserve this repository’s existing release rules. The GitHub checkpoint captures pushed work only.

## Moved topics

- [OBS filter and tool replacements](docs/agents/obs-filter-and-tool-replacements.md)
- [Countdown Timer placement](docs/agents/countdown-timer-placement.md)
- [Rendering work and performance comparisons](docs/agents/rendering-work-and-performance-comparisons.md)
- [Saved scene settings and source renames](docs/agents/saved-scene-settings-and-source-renames.md)
- [Checking setting names in the guide](docs/agents/checking-setting-names-in-the-guide.md)
- [Stream Deck controls and image settings](docs/agents/stream-deck-controls-and-image-settings.md)
- [Auto Frame and window transitions](docs/agents/auto-frame-and-window-transitions.md)
- [Additional materials and data patterns](docs/agents/additional-materials-and-data-patterns.md)
- [Dock and filter review (beta227)](docs/agents/dock-and-filter-review-beta227.md)
- [Names](docs/agents/names.md)
- [Folder map](docs/agents/folder-map.md)
- [Smart Key source filter](docs/agents/smart-key-source-filter.md)
- [Things that will bite you](docs/agents/things-that-will-bite-you-1.md)
