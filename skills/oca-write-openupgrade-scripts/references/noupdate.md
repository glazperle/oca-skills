# Review the noupdate changes

Records of a `noupdate` data file (sequences, crons, mail templates, record
rules, stages, default settings) are created on install and never touched
by a module update. When Odoo changes such a record between two versions,
the change does not reach existing databases unless a script loads it.
`noupdate_changes.xml` lists, per record, the fields whose value changed.

Go through it record by record and decide:

- **The code of `<version>` relies on it** (a domain, a new required value,
  a cron that must now run): load it.
- **A false positive**: the same value written another way
  (`[(4, ref(...))]` and `[Command.link(ref(...))]`), or a field the
  analysis compares but Odoo never reads: drop it.
- **A value users change** (a sequence prefix, a template text, the
  `active` flag of a cron, a stage name): loading it overwrites their
  choice in every database. Load it only when the new code needs it, and
  then say in the PR text which records are reset.

Load what applies in the post-migration:

```python
openupgrade.load_data(env, "<module>", "<dir>/noupdate_changes.xml")
```

Before loading, check what the file does to each record:

- **x2many fields** are written as a whole: a `None` or an empty command
  list empties the relation on every database.
- **A record the database no longer has** (deleted by a user, or by an
  earlier script) is created again from the few fields in the file, or the
  load fails on a required field. Drop it from the load, or write the
  fields with the ORM on the records that exist.
- **A record that moved to another module** is in the file of the module
  that owns it in `<version>`; the XML id must be moved first.
- **A field that changed shape** in `<version>`, maybe in another module
  (now related, computed or stored elsewhere), writes somewhere else when
  loaded: a related field writes its source record. Read the definition of
  each field of the file in `<version>` before loading it.

Write the decision under the lines of the records in
`upgrade_analysis_work.txt`, or at the end of the file when the analysis
has no line for them: `# DONE: post-migration: load noupdate changes,
except the sequence prefix (user setting)`.

# Drop the changes that do not apply

Do not edit `noupdate_changes.xml`: the analysis bot writes it again.
Write `noupdate_changes-transformation.xml` next to it, in the syntax of
view inheritance, one comment per change that says why, and pass it to
`load_data`:

```xml
<?xml version='1.0' encoding='utf-8'?>
<odoo>
    <!-- don't change Manufacture route -->
    <record id="route_warehouse0_manufacture" position="replace" />
    <!-- don't change active field of UOMs, and don't write the factor -->
    <xpath expr="./record[@id='product_uom_cm']/field[@name='factor']"
           position="replace" />
</odoo>
```

```python
openupgrade.load_data(
    env,
    "<module>",
    "<dir>/noupdate_changes.xml",
    xml_transformation_filename="<dir>/noupdate_changes-transformation.xml",
)
```

(The two examples are taken from the `mrp` and `uom` scripts of 19.0.)
Older series copied the file to `noupdate_changes_work.xml` instead; follow
the merged OCA scripts of the series you work on, not helpers your branch
may have. When nothing in the file applies,
do not load it, and say why in the analysis.

# Mail templates and translations

`load_data` writes the English value of a translated field. The other
languages keep their old text, and a template then mixes the new English
body with old translations. Delete the translations of the fields you
loaded, so that Odoo fills them again from the `.po` files of `<version>`:

```python
openupgrade.load_data(env, "sale", "19.0.1.2/noupdate_changes.xml")
openupgrade.delete_record_translations(
    env.cr,
    "sale",
    ["email_template_edi_sale", "mail_template_sale_confirmation"],
    ["body_html"],
)
```

A template that an administrator edited loses the edit, in every language,
when the new version is loaded. openupgradelib has no test for "edited by
hand", and `write_date` is no proof (the module update writes records
too). So for each template in the file:

- if the new body only changes wording or layout, weigh leaving it out
  (drop it with the transformation) against having stale templates;
- if the new code needs the change (a new placeholder, a renamed field in
  the template), load it;
- either way, list the templates in the PR text, so that the reviewer and
  the administrators know which ones are reset or left old.

A template or a stored QWeb text that uses a field renamed by your scripts
breaks at render time. Search `mail_template`, `ir_ui_view` (`arch_db`)
and `ir_act_server` (`code`) for the old field name, and fix or report the
hits.

# Obsolete noupdate records

Odoo deletes the records of a module that its data files no longer define,
except `noupdate` ones: those stay. For each `DEL ... (noupdate)` line,
decide in post:

- Not used anywhere: delete it with
  `openupgrade.delete_records_safely_by_xml_id(env, ["<module>.<id>"])`. It
  deletes in a savepoint and keeps the record when the database refuses
  (a foreign key that restricts).
- Used by user data: a safe delete still empties every `ondelete="set
  null"` reference to it (a stage, a source, a tag on business records).
  Look for references first (the many2one fields to its model). Move them
  to the record that replaces it in `<version>`, or keep the record and say
  why.
- Replaced by a record under a new XML id: rename the XML id in pre
  instead, so that the record and its references stay and the data file of
  `<version>` updates it.
