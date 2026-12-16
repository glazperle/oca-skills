---
name: oca-write-openupgrade-scripts
description: >-
  Writing the OpenUpgrade migration of one Odoo module in OCA/OpenUpgrade,
  from the claim to a tested branch: check that nobody works on it, build a
  database of the previous version as the CI does, annotate
  upgrade_analysis_work.txt line by line, write pre-, post- and
  end-migration scripts with openupgradelib, handle noupdate changes and
  renamed or merged modules, add the data and test files, run the migration
  twice, run pre-commit, mark the module in the coverage file, and draft the
  commit and the pull request text for a person to post. Use when asked to
  migrate the data of a module with OpenUpgrade, to write or fix a script in
  openupgrade_scripts, to annotate an upgrade analysis, or when a branch or
  a pull request is named "[20.0][OU-ADD]", "[OU-FIX]" or "[MIG] <module>"
  in OCA/OpenUpgrade, even if the user does not say "OpenUpgrade".
---

# Migrating the data of a module with OpenUpgrade

OpenUpgrade moves a database from one Odoo version to the next. For each
Odoo module it holds the analysis of what changed and the scripts that carry
the data across. This skill takes one module (or one module and the small
ones it needs) through the whole OCA procedure and ends with a tested branch
and the drafts of the commit and the PR text. A person opens the PR, posts
the claim and answers the review: the skill writes, it never publishes.

Migrating the code of an OCA addon is another job: see `oca-migrate-addon`.

## Requirements

| Needed for | Requirement | Check and fix |
|---|---|---|
| all | `git` and a clone of `OCA/OpenUpgrade` on the version branch | `git --version`; `git clone https://github.com/OCA/OpenUpgrade -b <version>` |
| 1, 12 | `gh` logged in to github.com, to read issues and PRs | `gh auth status`; `gh auth login` |
| 2, 7, 8 | Docker, or the Odoo sources of both versions with their Python requirements | `docker info`; or `./odoo-bin --version` in each checkout |
| 2, 7, 8 | A PostgreSQL server the Odoo of both versions can reach | `pg_isready`; start or install PostgreSQL |
| 7, 8 | `openupgradelib` in the Python of the target version, with the version module the series needs (20.0: `openupgrade_200`, see `versions/20.0.md`) | `pip show -f openupgradelib` lists `openupgrade_200.py`; `pip install git+https://github.com/OCA/openupgradelib` |
| 9 | `pre-commit` | `pre-commit --version`; `pip install pre-commit` |

## Procedure

`<version>` is the target version (`20.0`), `<previous>` the one before
(`19.0`) and `<module>` the technical name of the module. First read
`versions/<version>.md`, what is specific to the series, and apply it at
each step (for 20.0: [versions/20.0.md](versions/20.0.md)). If there is no
file for the version, say that the version is not covered and apply only
the reference files.

1. **Check that the module is free.** Find the version as
   [references/find-the-version.md](../../references/find-the-version.md)
   says; in OpenUpgrade the branch is the version. Then read
   [Before you start](references/coordination.md#before-you-start): the
   issue "Migration to version `<version>`", the open PRs, the status of the
   dependencies and the PRs the series is stacked on. If someone works on
   the module, stop and say who and where. For a fix or an improvement of
   a module that is already `Done` or `Partial`, see
   [Fixing a merged script](references/coordination.md#fixing-a-merged-script).
2. **Build the start database.** A database of `<previous>` with the module,
   its dependencies and demo data, saved as a template to copy for each run.
   See [Build the start database](references/runs.md#build-the-start-database).
   Run the migration once without any script of yours: what breaks, and
   where, is the first list of work.
3. **Annotate the analysis.** Copy `upgrade_analysis.txt` to
   `upgrade_analysis_work.txt` and give every line a verdict, as
   [references/analysis.md](references/analysis.md) says. Check each verdict
   against the source of both versions, not against the line alone.
4. **Write the scripts.** `pre-migration.py`, `post-migration.py` and
   `end-migration.py`, with openupgradelib, each only when needed. Every
   value that a `DEL` line would lose is carried over or its loss is
   justified in the analysis. See
   [references/scripts.md](references/scripts.md).
5. **noupdate data and module changes.** Review `noupdate_changes.xml` and
   load what applies ([references/noupdate.md](references/noupdate.md)).
   Check whether the module or its bridges were renamed, merged or removed
   ([references/modules.md](references/modules.md)).
6. **Write the tests.** `tests/data_<module>_migration.py` creates records
   on `<previous>`; `tests/test_<module>_migration.py` checks them after the
   migration. See [references/tests.md](references/tests.md).
7. **Run the migration.** Copy the template, run the data file on
   `<previous>`, migrate to `<version>` with the tests. The log has no
   `ERROR` of the module and the tests pass. Then run it again the way the CI
   does. See [Run the migration](references/runs.md#run-the-migration) and
   [Read the log](references/runs.md#read-the-log).
8. **Run the scripts a second time** on the migrated database: nothing
   fails and nothing changes. See
   [Check that the scripts are idempotent](references/runs.md#check-that-the-scripts-are-idempotent).
9. **Run pre-commit** on the files you changed and fix what it reports. See
   [Pre-commit](references/pull-request.md#pre-commit).
10. **Mark the module** in `docsource/modules<prev><cur>.rst` (for 20.0:
    `modules190-200.rst`). See
    [The coverage file](references/pull-request.md#the-coverage-file).
11. **Commit** with the OpenUpgrade titles. See
    [Commits and branch](references/pull-request.md#commits-and-branch).
12. **Draft the PR text** with the evidence of the runs, for a person to
    check and post. See
    [The PR text](references/pull-request.md#the-pr-text).

Finish with [Before you hand over](#before-you-hand-over).

## Rules

- **A person publishes.** Do not open the PR, push to an OCA repository,
  post the claim in the issue or comment on a PR. Draft the texts and say
  where they go. Under the OCA AI policy a person reads and owns every line
  first (see `oca-git`).
- **Generated files are read-only.** `upgrade_analysis.txt`,
  `noupdate_changes.xml` and `upgrade_general_log.txt` are rewritten by the
  analysis bot. Write your verdicts in `upgrade_analysis_work.txt` and your
  changes to the noupdate data in a transformation file (see
  [Drop the changes that do not apply](references/noupdate.md#drop-the-changes-that-do-not-apply)).
- **Every line gets a verdict, every verdict a reason.** A `NOTHING TO DO`
  without a reason is a guess the reviewer cannot check.
- **Data first.** A value that existed in `<previous>` and is lost or
  changed meaning in `<version>` is either carried over or named, with the
  reason, in the analysis and in the PR text.
- **Do what a new install of `<version>` would do.** When unsure how a
  record should look after the migration, install the module on an empty
  database of `<version>` and compare.
- **Generic data only.** The data files create their own records, with
  invented values like those of the Odoo demo data; they never reference
  demo records, which the CI database does not have. No names, counts or
  settings from a real database in scripts, tests, comments, commits or
  the PR text.
- **Scripts run twice without harm.** Guard each step so that a second run
  finds nothing to do (see
  [Write scripts that can run twice](references/scripts.md#write-scripts-that-can-run-twice)).
- **SQL for the large tables.** Lines, moves, messages and the like are
  filled with set-based SQL, not with the ORM row by row (see
  [SQL or ORM](references/scripts.md#sql-or-orm)).
- **Stay in your module.** A change needed in another module (a shared
  module, `apriori.py`) is its own commit with its own title, kept as small
  as possible, and said in the PR text. No helper module in
  `openupgrade_scripts/`: OCA keeps only `apriori.py` there. A helper that
  several modules need is a PR to openupgradelib. If the branch you start
  from has such a helper that is not upstream, do not use it in a script
  meant for OCA.
- **Check the source, not your memory.** Before you rely on a field, a
  method or a value of either version, read it in the source of that
  version.
- **The trailer of `oca-git` wins.** When the tool that runs you adds an AI
  to `Co-authored-by:` by default, leave it out and write `Assisted-by:`.

| Section | Read it when |
| --- | --- |
| [Before you start](references/coordination.md#before-you-start) | step 1 |
| [Fixing a merged script](references/coordination.md#fixing-a-merged-script) | the module is `Done` or `Partial` and needs a fix or the rest |
| [What a PR covers](references/coordination.md#what-a-pr-covers) | choosing the modules of the PR |
| [Stacked PRs](references/coordination.md#stacked-prs) | a module you need is in an open PR |
| [Build the start database](references/runs.md#build-the-start-database) | step 2 |
| [Run the migration](references/runs.md#run-the-migration) | steps 2 and 7 |
| [Run it as the CI does](references/runs.md#run-it-as-the-ci-does) | step 7, before the hand-over |
| [Read the log](references/runs.md#read-the-log) | after every run |
| [Check that the scripts are idempotent](references/runs.md#check-that-the-scripts-are-idempotent) | step 8 |
| [The analysis files](references/analysis.md#the-analysis-files) | step 3 |
| [Write a verdict](references/analysis.md#write-a-verdict) | annotating a line |
| [What each kind of line asks](references/analysis.md#what-each-kind-of-line-asks) | a line you have not met before |
| [Where the code goes](references/scripts.md#where-the-code-goes) | starting a script |
| [Carry the data across](references/scripts.md#carry-the-data-across) | a rename, a new field, a mapped value, a new model |
| [SQL or ORM](references/scripts.md#sql-or-orm) | filling a field |
| [Write scripts that can run twice](references/scripts.md#write-scripts-that-can-run-twice) | every script |
| [Review the noupdate changes](references/noupdate.md#review-the-noupdate-changes) | the module has a `noupdate_changes.xml` |
| [Drop the changes that do not apply](references/noupdate.md#drop-the-changes-that-do-not-apply) | a change of `noupdate_changes.xml` must not be loaded |
| [Mail templates and translations](references/noupdate.md#mail-templates-and-translations) | a changed record is a mail template or has translated fields |
| [Obsolete noupdate records](references/noupdate.md#obsolete-noupdate-records) | a `DEL` record was `noupdate` |
| [Renamed and merged modules](references/modules.md#renamed-and-merged-modules) | a module of `<previous>` is gone in `<version>` |
| [New modules](references/modules.md#new-modules) | the run installs a module, or the module is new |
| [Models and fields that move between modules](references/modules.md#models-and-fields-that-move-between-modules) | the analysis says "previously in module" or a model changes module |
| [Write the data file](references/tests.md#write-the-data-file) | step 6 |
| [Write the test file](references/tests.md#write-the-test-file) | step 6 |
| [Prove the test](references/tests.md#prove-the-test) | the tests pass |
| [Pre-commit](references/pull-request.md#pre-commit) | step 9 |
| [The coverage file](references/pull-request.md#the-coverage-file) | step 10 |
| [Commits and branch](references/pull-request.md#commits-and-branch) | step 11 |
| [The PR text](references/pull-request.md#the-pr-text) | step 12 |
| [Errors that stop the run](references/traps.md#errors-that-stop-the-run) | the migration fails |
| [Silent losses](references/traps.md#silent-losses) | the run passes and you look for what it did not do |
| [Log lines that are expected](references/traps.md#log-lines-that-are-expected) | an `ERROR` or `WARNING` not from your module |

## Before you hand over

- [ ] Nobody else works on the module (step 1), checked today.
- [ ] Every line of `upgrade_analysis_work.txt` has a verdict and a reason;
      the file matches the current `upgrade_analysis.txt` of the branch.
- [ ] No generated file is changed.
- [ ] Every `DEL` with data is carried over or justified.
- [ ] `noupdate_changes.xml` is reviewed: loaded, partly loaded through a
      transformation, or not loaded with the reason in the analysis.
- [ ] Removed, renamed and merged modules have an `apriori.py` entry or a
      reason; the run ends with no "inconsistent states".
- [ ] The data file creates its own records and the test fails without the
      scripts.
- [ ] Run on the demo database: no `ERROR` from the module, tests pass.
- [ ] Run as the CI does: tests pass.
- [ ] Second run of the scripts: no error, no change.
- [ ] pre-commit passes on the changed files.
- [ ] The coverage file marks the module, and every module the CI needs
      for it (see
      [What a PR covers](references/coordination.md#what-a-pr-covers)).
- [ ] One commit per module with an OpenUpgrade title; author is a real
      person; `Assisted-by:` when AI was involved.
- [ ] No data, name or count from a real database anywhere.
- [ ] The PR text is a draft with the runs, the open questions and the
      decisions a reviewer must know; it says that a person posts it.
- [ ] The `/ocabot migration <module>` lines for the PR are drafted.

Report to the user: the branch and its commits, the result of each run
with its counts, what is left open and why, and the drafts of the claim
comment, the PR text and the `/ocabot migration` lines.

## If an Odoo skill is also loaded

The Odoo skills (`odoo-git`, `odoo-guidelines`...) are written for the Odoo
repository and do not cover OpenUpgrade. Use this skill for the scripts and
`oca-git` for the commit trailers and the AI policy; the titles of
OpenUpgrade commits are the ones of
[Commits and branch](references/pull-request.md#commits-and-branch). Do not
use the `util` helpers of Odoo's own upgrade scripts: OpenUpgrade uses
openupgradelib.
