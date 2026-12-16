The functions below are those of `openupgradelib.openupgrade`, imported as
`from openupgradelib import openupgrade`. Read the docstring of a function
in the version of openupgradelib the CI installs before you use it: the
arguments are not all alike (`cr` or `env`, a dict or a list of tuples).

# Where the code goes

```python
# Copyright <year> <author>
# License AGPL-3.0 or later (https://www.gnu.org/licenses/agpl).
from openupgradelib import openupgrade


def _rename_note_fields(env):
    """One step, with a docstring that says why."""
    ...


@openupgrade.migrate()
def migrate(env, version):
    _rename_note_fields(env)
```

The copyright line names the person or company that answers for the
script; ask, do not invent one. When nobody can be asked, write only the
license line (pre-commit does not require the copyright line) and put the
question in the hand-over. The decorator runs the function in a savepoint and
logs where it fails; it skips the function when `version` is empty, that is
when the module is installed and not updated (see
[New modules](modules.md#new-modules)).

| Stage | Runs | Use it for |
| --- | --- | --- |
| `pre-migration.py` | before the module of `<version>` is loaded: its new fields and models are not in the registry yet | SQL only: rename fields, columns, tables, models and XML ids; keep old values in a legacy column; create and fill the columns of new stored fields; change values that would break the loading |
| `post-migration.py` | after the module's models are set up and its data files loaded | values that need the ORM of the module, `map_values` from a legacy column, loading the noupdate changes, deleting obsolete records |
| `end-migration.py` | after every module is loaded | steps that need modules loaded after this one (bridges, optional modules), and anything that must not be overwritten by a later module |

The scripts of a module run only when that module is in the run. A step
that depends on another module checks it:
`openupgrade.is_module_installed(env.cr, "<other>")`, or
`openupgrade.column_exists(env.cr, "<table>", "<column>")` for a column that
only an optional module creates. A query on a missing column stops the
whole run.

# Carry the data across

| Need | Function | Stage |
| --- | --- | --- |
| A field is renamed | `rename_fields(env, [(model, table, old, new)])`: column, field record, translations, filters and exports. The XML id of the field record keeps the old name, next to the new one Odoo adds: harmless | pre |
| Only a column is renamed | `rename_columns(env.cr, {table: [(old, new)]})` | pre |
| Keep the old value to use it later | `copy_columns(env.cr, {table: [(column, None, None)]})`; the copy is named `openupgrade.get_legacy_name(column)` | pre |
| Map old keys or values to new ones | A removed selection key that the module reads while it loads: an `UPDATE` on the rows still holding it, in pre. Otherwise `map_values(env.cr, legacy_column, column, [(old, new), ...], table=table)` | pre, or post after a copy in pre |
| A new stored field must not be computed by the ORM over the whole table | `add_fields(env, [(field, model, table, type, sql_type, module, init)])`, then fill it with one `UPDATE` | pre |
| A model is renamed | `rename_models(env.cr, [(old, new)])` and `rename_tables(env.cr, [(old_table, new_table)])` | pre |
| A model is merged into another | create the rows in the target, then `merge_models(env.cr, old, new, ref_field)` for the references | pre or post |
| An XML id is renamed | `rename_xmlids(env.cr, [("module.old", "module.new")])` | pre |
| A record must be deleted | `delete_records_safely_by_xml_id(env, ["module.id"])`: skips records still in use | post |
| The noupdate flag changes | `set_xml_ids_noupdate_value(env, module, [names], value)` | pre |
| A many2one becomes a many2many | `m2o_to_x2m(env.cr, model, table, field, source_field)` | post |
| A field becomes company dependent | `convert_to_company_dependent(env, model, origin, destination)` | post |
| A field or model moves to another module | `update_module_moved_fields`, `update_module_moved_models` | pre |
| Anything else | `logged_query(env.cr, query, args)`: logs the query and the rows it touched | any |

- Pass values as query parameters. Build table and column names with
  `psycopg2.sql` or `odoo.tools.SQL`, never with values in an f-string.
- When a value of `<previous>` has no place in `<version>`, the column
  stays in the database: the framework does not drop columns or tables.
  Say in the analysis what is lost for the user, and that the old column
  still holds it.
- When the analysis is silent but the behaviour changed (a setting that
  moved from a group to a field, a default that moved from `ir.default`
  to a company field), the data of `<previous>` still has to reach the
  place `<version>` reads. Find those cases in the source, not only in the
  analysis.

# SQL or ORM

The ORM writes one row at a time and triggers computes, tracking and mail.
On a table of lines or moves that is hours, or memory errors. Rules:

- A stored field computed for every row of a large table is created and
  filled in pre with SQL that does what the compute does. Odoo computes a
  stored field for all rows only when it creates its column; a column you
  created and filled is left alone.
- The SQL does exactly what the compute does: the same filters (archived
  records, states, companies), the same rounding (to the currency or the
  unit, half up, as the ORM rounds) and the same treatment of `NULL`.
  Write the test against the value the compute gives.
- Translated fields are `jsonb` (`{"en_US": "...", "fr_FR": "..."}`): read
  `name->>'en_US'` and keep the other languages. Company dependent fields
  are `jsonb` keyed by company id.
- SQL sees every record of every company, with no access rule: that is
  what a migration needs, but filter as the compute does.
- Use the ORM for few records (companies, settings, templates), for logic
  too large to copy safely, and in post or end only. After SQL that changes
  records the ORM has read, call `env.invalidate_all()`.

# Write scripts that can run twice

A run is repeated after a crash, and a reviewer runs the scripts again
(see
[Check that the scripts are idempotent](runs.md#check-that-the-scripts-are-idempotent)).
Each step finds its work done and does nothing:

- `copy_columns`, `rename_columns` and `rename_tables` fail when run twice:
  guard them with `openupgrade.column_exists` or
  `openupgrade.table_exists`.
- `rename_fields`, `rename_xmlids`, `add_fields` and `add_columns` skip
  what is already done (`add_fields` logs a warning).
- An `UPDATE` only touches rows still in the old state (`WHERE <new> IS
  NULL`, `WHERE state = '<old key>'`).
- An `INSERT` checks that the row is not there yet (`WHERE NOT EXISTS`,
  `ON CONFLICT DO NOTHING`).
- A step that reads old values reads them from the legacy column, never
  from the column it already rewrote, and only writes the rows that still
  hold what the first run left: a second run must not undo what users
  changed since.
- Do not use the `version` argument to detect a second run: it is the same
  both times.
