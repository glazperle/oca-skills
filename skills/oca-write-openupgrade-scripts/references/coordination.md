`<version>` is the target version (`20.0`), `<previous>` the one before it,
`<module>` the module, and `modules<prev><cur>.rst` the coverage file of the
series (`docsource/modules190-200.rst` for 20.0).

# Before you start

OpenUpgrade asks for one PR per module and for no duplicate work. Check, in
this order, and write down what you found with the date:

1. **The issue of the series.** `gh issue list -R OCA/OpenUpgrade --search
   "Migration to version <version>" --state all`. Read its body and every
   comment: people claim modules there ("Claiming `hr`..."), and the
   maintainers say what they need first. A claim with no PR is still a
   claim.
2. **Open and closed PRs.** `gh pr list -R OCA/OpenUpgrade --base <version>
   --state all --search "<module>"`. Search the module name in the PR
   titles and in the changed files of the open PRs: a PR titled
   "`product + dependencies`" can hold your module. A PR of a stack can
   carry the whole analysis, so filter its files on scripts and tests, and
   page through them (`gh pr view --json files` stops at 100):
   `gh api repos/OCA/OpenUpgrade/pulls/<n>/files --paginate --jq
   '.[].filename' | grep -E 'migration\.py|tests/'`.
3. **The coverage file.** The row of the module in
   `docsource/modules<prev><cur>.rst` on the version branch: `Done`,
   `Partial` and `Nothing to do` mean that someone did it already. For a
   fix of their work, see [Fixing a merged script](#fixing-a-merged-script).
4. **The dependencies.** Read `depends` in the `__manifest__.py` of the
   module in `<previous>` and in `<version>`, and look up each dependency in
   the coverage file. A dependency without status is migrated first, or in
   the same PR when it is small (see [What a PR covers](#what-a-pr-covers)).
   The CI runs only the modules that have a status, so a dependency without
   one also breaks your test. When your branch has scripts for a
   dependency that are in no OCA PR (work of your own, not yet proposed),
   your tests ran on them: list those modules in the PR text, which waits
   for them.
5. **What the module is.** Is it still in `<version>`? Was it renamed or
   merged (see `apriori.py` and `modules.md`)? Is it new?

If the module is claimed or in a PR, stop: report who and where, and offer
to review or test that PR instead. Reviews and tests of the open PRs are
what the maintainers ask for most; a second version of the same work is
not.

If the module is free, draft the claim comment for the person to post on
the issue. One or two sentences: the module, the version, and when a PR is
expected. Say that AI was involved, as `oca-git` asks.

The modules of the series are tracked in a checklist in the body of the
issue (`- [ ] <module> - By @<login> - #<pr>`). A PR gets there when the
person posts `/ocabot migration <module>` on it, one line per module of
the PR; the dependency check of OpenUpgrade reads that list and labels the
PRs "Dependency OK" or "Blocked by dependency". Draft those lines with the
PR text.

# Fixing a merged script

A fix (`[OU-FIX]`) or an improvement (`[OU-IMP]`) of a module that is
`Done`, or the completion of a `Partial` one, starts from a module that
has a status: that is expected, not a reason to stop. Check instead that no
open PR and no comment of the issue covers the same fix, and read the PR
that merged the script, to keep its decisions unless they are the bug.
Then follow the procedure for the part you change: the verdicts of the
lines it touches, the scripts, a test that fails without the fix, the
runs. The status of the module changes only from `Partial` to `Done`.

# What a PR covers

- One module per PR, or one module "and dependencies" when the
  dependencies are small and nobody else covers them. The title names the
  main module.
- A module with nothing to migrate gets its own small PR, or rides along
  with the module that needs it.
- The CI sets every module without a status in the coverage file to
  `uninstalled` before the run (see
  [Run it as the CI does](runs.md#run-it-as-the-ci-does)). So the PR marks
  the module **and** every module the run needs: its dependencies, and the
  `auto_install` modules that would otherwise be installed fresh on top of
  the old data. Check that list with a CI-like run, not by reading. An
  `auto_install` module whose own dependencies have no status either
  cannot be marked alone: when the run installs it again without error,
  leave it and say so in the PR text.
- A module removed in `<version>` and merged into another (`|del|` in the
  coverage file): without a status the CI sets it to `uninstalled` before
  the run, so the merge itself is not tested; with one, it stays installed
  and the run merges it. The series differ (19.0 marks some merged rows
  `Done`; 20.0 has none marked yet): follow the rows of the series and say
  what you chose.
- A change to `apriori.py`, to the framework or to a module someone else
  owns is a separate commit, and usually a separate PR.

# Stacked PRs

At the start of a series the first PRs (base, then mail, then the modules
everyone needs) stay open for a while, and later PRs build on them. Their
body says `depends on` with a list of PRs.

- Read the `depends on` list of the open PRs of the series. When your
  module needs one of them, branch from the head of that PR (fetch it with
  `git fetch origin pull/<n>/head:<n>`) and say so in your PR text
  ("depends on #<n>").
- Do not copy the commits of the PR you depend on into yours under your
  name. Rebase your branch on the version branch once they are merged.
- If the PR you depend on needs a change for your module, that change is a
  review comment on that PR, drafted for the person, not a commit in yours.
- When the version branch has no analysis files yet, module PRs wait: a PR
  that carries the first analysis buries its own change.
