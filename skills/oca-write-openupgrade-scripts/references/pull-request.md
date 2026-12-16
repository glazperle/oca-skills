# Pre-commit

OpenUpgrade has the OCA pre-commit configuration (`.pre-commit-config.yaml`
of the branch); its workflow runs `pre-commit run --all-files` with Python
3.12.

```
pre-commit run --files <the files you changed>
```

pre-commit needs a git repository and `git`: run it in the clone, or, in a
copy made with `git archive`, after `git init && git add -A` (a slim Python
image has no `git`: install it). The first run downloads the hooks.

Fix what it reports in your files. Commit the files that the hooks
rewrite. A failure in a file you did not touch is not yours: say so in the
PR text rather than fixing it in the same commit. Silence a check only with
a comment that says why, as the scripts of the branch do for the same
check.

# The coverage file

`docsource/modules<prev><cur>.rst` (`modules190-200.rst` for 20.0) is a
reStructuredText grid table, one row per module:

```
| sale_management                                   |Done                  |                                                 |
| |del| hr_contract                                 |Done                  |Merged into hr.                                  |
```

- Status `Done` when every line has a `DONE` or `NOTHING TO DO` verdict,
  `Partial` when a `TODO` is left (say what in the third column), `Nothing
  to do` when no line asks for a script.
- Keep every line of the table the same width as the others: a row that is
  one character longer breaks the build of the documentation.
- Mark every module the CI run of your PR needs (see
  [What a PR covers](coordination.md#what-a-pr-covers)). A module you mark
  `Nothing to do` has its analysis annotated too, when it has one.
- The row goes in the same commit as the scripts of the module.

# Commits and branch

Branch from the version branch, or from the head of the PR you depend on
(see [Stacked PRs](coordination.md#stacked-prs)): `<version>-mig-<module>`.

The titles in use in the merged PRs of the recent series:

| Change | Commit title |
| --- | --- |
| Scripts for a module | `[OU-ADD] <module>: Migration scripts`, or `[MIG] <module>` |
| A module with nothing to do | `[OU-ADD] <module>: Nothing to do` |
| A module renamed, merged or obsolete (`apriori.py`) | `[IMP] apriori: <module> merged into <target>` (merged 20.0 PRs), `[OU-ADD] <module>: Merged into <target>` (19.0) |
| A fix of a merged script | `[OU-FIX] <module>: <summary>` |
| An improvement of a merged script | `[OU-IMP] <module>: <summary>` |

Both forms of the first row are used; take the one of the last merged PRs
of the series (`gh pr list -R OCA/OpenUpgrade --base <version> --state
merged`). Early in a series, when no module PR is merged yet, take the
form of the open PRs the series is stacked on. The PR title is the commit
title with the version in front: `[20.0][OU-ADD] <module>: Migration
scripts`.

- One commit per module: analysis, scripts, tests and the row of the
  coverage file together. A fix to another module is its own commit.
- The author is the person who answers for the code, with their real name
  and address. Add `Assisted-by:` lines when AI was involved, as `oca-git`
  says; never an AI in `Co-authored-by:`.
- The body says what the scripts do and why, in a few lines; the details
  are in the analysis.

# The PR text

Draft it for the person who opens the PR. They check every point, change
what they want, and post it. Keep it generic: no data, names or numbers
from a real database.

```markdown
Migration scripts for `<module>` from <previous> to <version>.

depends on:

- [ ] #<n>

## What the scripts do

- `<model>.<field>`: <what happens to existing rows, and why>.

## Decisions for the reviewers

- <choice>: <why, and the alternative>.
- noupdate: <records loaded, records left out, templates reset>.

## Tests

- Database: <previous> with `<module>`, its dependencies and demo data,
  plus `data_<module>_migration.py`.
- Migration: exit code <n>, `<N> failed, <M> error(s) of <K> tests`.
  ERROR lines: <none, or which and why they are not from this module>.
- Without the scripts: <these tests> fail.
- As the CI does (`<previous>.psql`, modules with a status): <result>.
- Second run of all scripts: no error, no change in <what you compared>.

## Not covered

- <what is left, and why>.

Assisted-by: <tool and model>
```

Leave out the sections that are empty, except Tests. Next to the PR text,
give the person:

- the comment to post on the PR once it is open, one line per module of
  the PR, so that the module enters the checklist of the issue (see
  [Before you start](coordination.md#before-you-start)):

  ```
  /ocabot migration <module>
  ```

- the claim comment for the issue, if it is not posted yet;
- the list of PRs this one depends on.
