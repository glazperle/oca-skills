# oca-skills

Agent skills for working with the OCA conventions, for Claude Code and the
other coding agents. Each skill is standalone:
none of them depends on an Odoo skill.

## Skills

| Skill | Status |
| --- | --- |
| `oca-git` | done |
| `oca-audit-security` | done; derived from `odoo-security` and rewritten; rules in `generic.md`, `16-to-19.md` and `20-and-later.md` |
| `oca-guidelines` | done; versions 16.0 to 20.0 in `versions/` |
| `oca-web-guidelines` | done; JavaScript, Owl templates and CSS |
| `oca-migrate-addon` | done; migrating a module between 16.0 and 20.0 |
| `oca-review-pr` | done; drafts a review for a person to verify and post |
| `oca-write-openupgrade-scripts` | done; the OpenUpgrade scripts of one module, up to a tested branch and a PR text for a person to post; 20.0 in `versions/` |

Planned for a second batch: `oca-module-docs`, `oca-new-module`, `oca-ci`.
`oca-ci` would run pre-commit and the module tests locally as the CI does. Two
lessons to start from: use the Python version the CI pins, and read the
`tests.result` line rather than the tail of the log.

## Install

### Claude Code

The repository is a plugin marketplace (`oca`) with one plugin, `oca-skills`:

```bash
claude plugin marketplace add OCA/oca-skills
claude plugin install oca-skills@oca                  # all your projects
claude plugin install oca-skills@oca --scope project  # this repository only
```

Or in a session: `/plugin install oca-skills --marketplace OCA/oca-skills`.
The skills are then called `/oca-skills:<skill>`. Update with
`claude plugin update oca-skills@oca`.

If you installed the skills with an earlier `scripts/install.sh`, remove the
copies first (`rm -rf ~/.claude/skills/oca-*`, and `.claude/skills/oca-*` in
your projects), or each skill shows up twice.

### Other agents

Codex, OpenCode, GitHub Copilot, Cursor and Gemini CLI read skills from
`~/.agents/skills` (and `.agents/skills` in a project). From a clone:

```bash
scripts/install.sh --project ~/src/my-repo  # for one repository only
scripts/install.sh                          # for all your projects
```

It copies `skills/` and `references/` to `.agents/`, keeping the layout the
skills link to. Run it again after `git pull` to update. Tools that copy one
skill folder at a time (`npx skills`, `gh skill`) leave `references/` out: use
the script instead.

OpenCode can also read the clone in place, with no copy: add
`"skills": {"paths": ["<clone>/skills"]}` to its `opencode.json`.

Open a new session of the agent to load the skills.

## Test it

```bash
python3 -m unittest discover -s tests -v    # tests of the validator and install.sh
python3 scripts/check_skills.py             # format, links and anchors of the skills, manifests
claude plugin validate .                    # the plugin and marketplace manifests
claude --plugin-dir .                       # a session with this tree as the plugin
```

The real test, in Claude Code: ask it to "write the commit message for this
change in an OCA module". It should follow the format in
`skills/oca-git/SKILL.md`.

A GitHub workflow (`.github/workflows/ci.yml`) runs the first two on every
push and pull request.

## Why they do not inherit from the Odoo skills

Odoo publishes its skills inside each branch of `odoo/odoo`, and they all have
the same name (`odoo-guidelines` in 20.0, in 21.0...). Only one of them can be
loaded on a machine, and there is no way to ask for "the one of the module's
version". That is why the OCA skills carry their complete rules. The Odoo
skills are useful as reading material when writing a new skill, with no
automatic dependency.