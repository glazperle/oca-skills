# The analysis files

Each module has a folder `openupgrade_scripts/scripts/<module>/<dir>/`, where
`<dir>` is the full version of the module in the target version
(`20.0.1.3`). The scripts in it run when the installed version is lower.
The folder holds:

| File | Who writes it |
| --- | --- |
| `upgrade_analysis.txt` | the analysis bot, from the two versions; never edit it |
| `noupdate_changes.xml` | the bot: the changes to `noupdate` records; never edit it |
| `upgrade_analysis_work.txt` | you: a copy of the analysis with a verdict under each line |
| `pre-`, `post-`, `end-migration.py` | you |
| `upgrade_general_log.txt` | the bot, in `base` only: the models and modules that are gone |

The bot reruns the analysis and opens "Update analysis files" PRs. When
the module version changes, the folder name changes with it: move your
files to the new folder. When `upgrade_analysis.txt` changes, bring
`upgrade_analysis_work.txt` in line with it.

The analysis has three parts: the models (`new model`, `obsolete model`,
with `(renamed to ...)` or `(merged to ...)` when `apriori.py` says so),
the fields (`module / model / field (type) : change`), and the XML records
(`NEW` or `DEL` `<model>: <xml id>`, with `(noupdate)` and `[renamed from
... module]`). It is built from databases without demo data: demo records
do not show up in it.

# Write a verdict

```
cp upgrade_analysis.txt upgrade_analysis_work.txt
```

Under each line, or under a group of lines that belong together, write one
comment:

- `# DONE: <stage>: <what>`, where the stage is `pre-migration`,
  `post-migration` or `end-migration`: `# DONE: pre-migration: rename
  default_description to default_note`.
- `# NOTHING TO DO: <why>`: `# NOTHING TO DO: not stored`, `# NOTHING TO
  DO: new feature, the default fits existing rows`.
- `# TODO: <what is left>` only for what you leave open on purpose, and the
  module is then `Partial`, not `Done`.

Rules:

- Group the `NEW` and the `DEL` line of a rename and put them side by side
  with one verdict. Group the `NEW`/`DEL` lines of views, actions and menus
  under one `# NOTHING TO DO`. Keep the order of the sections.
- The reason is checked in the source of both versions: the field
  definition, its compute, its default, where it is read. "Not stored" is
  read in the field, not guessed from the name.
- A verdict says what happens to the existing rows. "New field" is not a
  reason: say why the default or the compute gives existing rows the right
  value.
- Write verdicts in English, generic: no counts or names from a database.
- After regrouping, check that the work file still holds every line of the
  analysis, and nothing else:

  ```
  diff <(grep -v '^#' upgrade_analysis_work.txt | grep -v '^$' | sort) \
       <(grep -v '^$' upgrade_analysis.txt | sort)
  ```

# What each kind of line asks

| Line | What to check | Usual verdict |
| --- | --- | --- |
| `NEW` field, not required, no compute | Should existing rows get a value other than empty? Look for a field of `<previous>` with the same meaning, maybe in another model. | nothing to do, or fill it |
| `DEL` field | Is the value somewhere in `<version>`? Pair it with a `NEW` of the same type, model and meaning. If not, the data is lost: say so or carry it over. The column stays in the database (the framework does not drop columns). | rename, move or justify |
| A `DEL` and a `NEW` with the same type and relation on one model | Usually a rename. Confirm in the source that the meaning is the same. | `rename_fields` in pre |
| `NEW required` | Rows of `<previous>` have no value. The ORM fills the default when it adds the column; without a default the column stays nullable and the log says `Missing not-null constraint`. | fill in pre, or nothing when the default fits |
| `NEW isfunction: function, stored`, `is now stored` | Odoo computes a stored field for every row when it creates its column (`update_db` in `odoo/orm/fields.py`). Fine on small tables; on large ones precompute it with SQL. A one2many or many2many has no column of its own: a new stored computed x2many is **never** computed on update, and stays empty for existing records until a script fills it (for a one2many: the many2one on the other side). | nothing to do, precompute, or fill |
| `now a function` (was a plain field) | The stored values stay until a dependency changes, then the compute overwrites them. Will the compute give the same values? If not, rows that held a value set by hand lose it. | justify, or keep the old value elsewhere |
| `not stored anymore`, `NEW stored: False` | The column stays and is not read. | nothing to do |
| `type is now '<t>' ('<old>')` | The ORM casts the column in place (`ALTER COLUMN ... USING <column>::<type>`, `convert_column` in `odoo/tools/sql.py`). Float to integer rounds. A value that does not cast stops the run (a colour `#RRGGBB` to integer). A cast that works can still change the meaning, and a change of model (many2one to many2many) is no cast at all: copy the column in pre and convert in post. | nothing to do, or copy and convert |
| `relation is now '<model>'` | The ids point to another table: map them. | map |
| `selection_keys removed`, `selection_keys is now` | Rows holding a removed key keep it and break in the views or the code. Map each old key to the new one that the code of `<version>` treats the same way. Do it in pre with an `UPDATE` on the rows still holding the old key: the module may read them while it loads. Keep a legacy copy only when the old value is worth keeping. | `UPDATE` in pre, or `map_values` |
| `selection_keys added` | New option; existing rows keep their value. | nothing to do |
| `now company_dependent`, `type is now 'json'` | The column changes shape: per company, or JSON. Check how the ORM or `base` converts it before writing anything. | check, then decide |
| `previously in module <m>`, `module <m> now '<m2>'` | The field or model moved to another module; the data stays. Check that the XML ids of the field and its selections moved too. | usually nothing to do |
| `obsolete model` | Where did its records go? A new model, a new field, nowhere? | move or justify |
| `obsolete model ... (renamed to ...)` | Rename the model and its table (unless the new one exists). | `rename_models`, `rename_tables` |
| `obsolete model ... (merged to ...)` | The records go into the other model: create them there and repoint the references. | script, often in `base` |
| `new model` | New records only, unless an old model or old fields held its data. | nothing to do or fill |
| `NEW`/`DEL` `ir.ui.view`, `ir.actions.*`, `ir.ui.menu` | Odoo deletes the old records and creates the new ones on update. | nothing to do |
| `NEW`/`DEL` access rows and record rules | Odoo replaces them on update; check the series file for a change of model. | nothing to do |
| `DEL <model>: <id> (noupdate)` | Odoo does not delete `noupdate` records. Delete it when nothing uses it; leave it when it may be in use. See [Obsolete noupdate records](noupdate.md#obsolete-noupdate-records). | delete safely or justify |
| `NEW <model>: <id> (noupdate)` | Created on update, unless a record of `<previous>` is the same thing under another id: then rename the id first, or the data gets a duplicate. | nothing to do or `rename_xmlids` |
| `DEL x` and `NEW y` of the same record under another id | Same record, new id: rename the XML id in pre so the record is kept and updated. | `rename_xmlids` |
| `(noupdate switched)` | The `noupdate` flag of a record changed. Set it to the new value in pre if the update should touch the record (or must not). | `set_xml_ids_noupdate_value` |
| `[renamed from <m> module]` | The record moved with a module rename or merge; `apriori.py` handles it. | nothing to do |
