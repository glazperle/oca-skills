# Renamed and merged modules

`openupgrade_scripts/apriori.py` holds four mappings:

| Name | Holds | Used by |
| --- | --- | --- |
| `renamed_modules` | old module name: new module name | the pre-migration of `base` (`update_module_names`) |
| `merged_modules` | old module name: existing module it went into | the same, with `merge_modules=True` |
| `renamed_models` | old model: new model | the analysis only |
| `merged_models` | old model: model it went into | the analysis only |

`base` renames the module records, their XML ids and translations before
any other module loads, so the records of the old module are kept and
updated, not deleted and created again.

Find every module of `<previous>` that is gone in `<version>`: compare the
`__manifest__.py` files of both versions (a folder can stay behind with
only its translations), and read the `|del|` rows of the coverage file and
`upgrade_general_log.txt` of `base`. For each one:

- **It has an entry**: nothing to do.
- **Its features moved to another module** (often a dependency, sometimes
  a bridge that only had a manifest and is now empty): add it to
  `merged_modules`, with the target module. Read the Odoo commit that
  removed it to find the target. An empty bridge names none: merge it into
  one of the modules it bridged, which are installed wherever it was, and
  say which and why.
- **It is obsolete with no successor**: there is no fixed practice. Some
  of these modules get no entry and stay behind; for others an entry
  merges them into the module they extended, so that they leave no state
  behind (a PR titled "<module>: Obsolete in <version>"). Say which one
  you propose and what the user loses.

Without an entry the old module stays `to upgrade`, and the run ends with
`Some modules have inconsistent states, some dependencies may be missing`
(`odoo/modules/loading.py`). Check for it after every run of your module.

Order in the mappings: the Odoo modules first, sorted by name, under
`# odoo`; then `# odoo/enterprise`; then the OCA modules under
`# OCA/<repository>`. A change to `apriori.py` is its own commit, with
the title of
[Commits and branch](pull-request.md#commits-and-branch), and usually its
own PR. The
analysis of a renamed module is only right once `apriori.py` knows the
rename: before that, its records show as `NEW` and `DEL`.

# New modules

The framework installs a module during the run when it is `auto_install`
and its dependencies are installed or being updated (the `update_list`
patch of `openupgrade_framework`). That is how a module new in
`<version>`, or one that took over part of an old one, arrives. List the
modules the run installed (compare `ir_module_module` before and after)
and check each one that touches your data.

- **Scripts of a module that is installed, not updated**, run only when
  asked: the framework forces the pre-migration of every module of the
  graph, and the function needs `@openupgrade.migrate(no_version=True)`,
  or the decorator skips it for an empty version.
- **A new module that takes over models or records of an old one** moves
  them in its own pre-migration, before its tables are created: the model
  (`update_module_moved_models`), the XML ids (`rename_xmlids`), and the
  tables when the name changes (`rename_models`, `rename_tables`). If it
  does not, it creates empty tables next to the old ones, or fails on a
  constraint the old rows break.
- **Install hooks do not run on update.** A record that a fresh install of
  `<version>` creates in a `post_init_hook` is missing for a module that
  was already installed and is only updated. Compare with a fresh install;
  when the code needs the record, create it in a script.
- **A feature that became a module of its own.** When `<version>` moves a
  feature of your module into a new module that is not `auto_install`,
  decide from the data whether to install it (`button_install` on the
  module record in the pre-migration of your module): the records or the
  setting of the feature exist, or not. Installing it everywhere changes
  databases that never used it; never installing it hides data. Say what
  you chose in the PR text: it is a decision for the reviewers.

The coverage file marks new modules with `|new|`. Give them a status like
any other module the CI must run.

# Models and fields that move between modules

`previously in module <m>` (a field) and `module <m> now '<m2>'` (a
model) mean that the definition moved; the column and the rows stay.

- **A field**: Odoo and OpenUpgrade move its XML id themselves (see the
  docstring of `update_module_moved_fields`). Usually nothing to do.
- **A model**: its records keep XML ids of the old module. The old module
  no longer loads them, so Odoo deletes them at the end of its update (or
  keeps them, when `noupdate`), and the new module creates new ones next
  to them. Move them in pre-migration, in the module that is loaded first:
  `update_module_moved_models(env.cr, model, old_module, new_module)`
  moves the XML id of the model and of all its records; `rename_xmlids`
  moves single records.
- When a model moves into a module that is loaded before the old one,
  the new module creates its table first. Rename the old table to the new
  name in the pre-migration of the new module, or the old rows are left
  in a table nobody reads.
