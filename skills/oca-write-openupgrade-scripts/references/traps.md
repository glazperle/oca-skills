# Errors that stop the run

The first error stops the run; the module being loaded is in the lines
above it. Compare with the run without your scripts (step 2 of the
procedure): an error that was there before is not caused by you, but it
may still be yours to fix if it is in your module.

| Error | Usual cause | Fix |
| --- | --- | --- |
| A compute fails while the module loads (`Expected singleton`, a `None` in arithmetic) | A new stored compute reads a field your pre-migration has not renamed yet, so it sees empty values. | Rename the field in pre; precompute the new field in SQL. |
| `duplicate key value violates unique constraint` while data files load | A record of `<previous>` and a new record of `<version>` are the same thing under two XML ids, or an `auto_install` module is installed fresh on top of its old tables. | `rename_xmlids` in pre; give the module a status, or a script. |
| `invalid input syntax for type ...` | The ORM casts a column to a new type and a value does not cast. | Convert the values in pre, before the cast. |
| `Wrong value for <model>.<field>` | A selection key removed in `<version>` is still in the rows, and code reads them while the module loads. | Map the values in pre, not post. |
| `KeyError: '<model>'` | A renamed model is used before it is renamed. | `rename_models` (and `rename_tables`) in the pre-migration of the module loaded first. |
| `column "..." does not exist` in your script | The column belongs to a module that is not installed, or not loaded yet. | Guard with `column_exists`, or move the step to post or end. |
| A foreign key violation on a relation table | A table of `<previous>` (often of a wizard) is reused by `<version>` with other targets. | Empty or drop the old table in pre when it holds no data to keep. |
| `Some modules have inconsistent states` (logged as `ERROR`, the run goes on) | A module of `<previous>` is gone without an `apriori.py` entry. | See [Renamed and merged modules](modules.md#renamed-and-merged-modules). |

# Silent losses

A run that passes can still lose data or change behaviour. Look for these
on purpose, and compare with a fresh install of `<version>` where unsure.

- **A field that became computed** keeps its stored values until one of
  its dependencies changes; then the compute overwrites what users set by
  hand. Any script that writes a dependency through the ORM triggers it.
- **Deleting obsolete records** empties every `ondelete="set null"`
  reference to them on business records.
- **Translations** of records loaded from `noupdate_changes.xml` stay old
  unless deleted (see
  [Mail templates and translations](noupdate.md#mail-templates-and-translations)).
- **Install hooks** do not run on update: records a fresh install creates
  in a hook are missing.
- **noupdate records** (record rules or access records, crons, templates,
  settings) keep the values of `<previous>` unless loaded. Compare the
  ones that change behaviour, the `active` flag of access records
  included, with a fresh install.
- **Menus**: `<menuitem groups="...">` only adds groups
  (`Command.link` in `odoo/tools/convert.py`). A group that `<version>`
  removed from a menu stays on it in migrated databases.
- **A setting that moved** (from an `ir.default` or an
  `ir.config_parameter` to a field of the company, or the other way): the
  new place starts empty unless a script copies the old one, and an old
  `ir.default` left behind can override the new setting.
- **Text stored in the database** that names a renamed field or model:
  mail templates, server actions, views stored in the database, website
  pages. `rename_fields` updates filters and exports, not these.
- **The ORM skips archived records** in a `search` by default: a fill done
  with the ORM misses them; with SQL it does not.
- **Per company values** (`company_dependent` fields, records of other
  companies) are easy to fill for the first company only.

# Log lines that are expected

These appear in runs that are fine. Do not report them as findings of
your module, but say in the PR text which ones the run had.

- `bad query: DELETE FROM ...` (`ERROR`, with a foreign key error)
  followed by `Could not delete obsolete record with ids ... of model ...`
  (`WARNING`): once all modules are loaded, Odoo deletes the records whose
  XML id `<version>` no longer defines (`_process_end` of `ir.model.data`),
  and the framework keeps the ones still referenced. On a demo database
  these are mostly demo records. Check that none of them is a record your
  scripts should have moved.
- `Not dropping the column of field ...` and `Not dropping the table or
  view of model ...`: the framework keeps old columns and tables on
  purpose.
- `Can't render custom view ...`: view validation is off during the
  migration. Review the views of your module that it names.
- `Missing not-null constraint on <model>.<field>` of a model that is not
  yours.
- `XMLID ... not found when renaming`: `rename_xmlids` found nothing to
  rename, as on a second run or a database without that record.
- `'migrate' decorator: failed to inspect the frame above`: a script was
  called by hand, outside Odoo's migration loader, as in the second run of
  [Check that the scripts are idempotent](runs.md#check-that-the-scripts-are-idempotent).
