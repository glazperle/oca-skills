Both files live in `openupgrade_scripts/scripts/<module>/tests/`, next to
the version folders, not inside one. Odoo finds `tests/test_*.py` in the
upgrade path by itself (`_get_upgrade_test_modules` in
`odoo/tests/loader.py`): no `__init__.py`.

# Write the data file

`tests/data_<module>_migration.py` is a script for the `odoo shell` of
`<previous>`. It runs before the migration and creates the records the
test checks afterwards.

```python
env = locals().get("env")

partner = env["res.partner"].create({"name": "OU sale: partner"})
order = env["sale.order"].create({"partner_id": partner.id})
...
env.cr.commit()
```

- **One record per case your scripts handle**: each renamed field set,
  each old key of a mapped selection, each input of a precomputed field,
  and the edge cases (empty values, archived records, a second company,
  another currency, a value that must round). Add one record that the
  migration must leave as it is.
- **No demo records.** The CI database has no demo data from 19.0 on, and
  sets `demo=False`. Create partners, products and the like yourself;
  `env.ref` only records that a data file (not a demo file) creates: units
  of measure, stock locations, `base.main_company`.
- **Names that say what they test**, unique in the database, so that the
  test finds the records by name.
- **The API of `<previous>`**: the script runs with the old code, and the
  old field names.
- **SQL is allowed** to create a state that real databases have and the
  user interface of `<previous>` cannot make (values left by an earlier
  migration, a record changed long after its creation).
- **Self-contained.** The data files of all modules run on the same
  database in the order of their names, and all modules are installed on
  the CI database: do not rely on the records of another data file, and
  run yours on the CI database once (see
  [Run it as the CI does](runs.md#run-it-as-the-ci-does)).
- **Accounting data** (invoices, moves) needs accounts and a journal: a
  database may have no chart of accounts, or another one. Create the
  accounts and the journal the records need, or take those of the
  company's chart when it has one.

# Write the test file

```python
from odoo.tests import TransactionCase, tagged

from odoo.addons.openupgrade_framework import openupgrade_test


@openupgrade_test
class TestSaleMigration(TransactionCase):
    def test_partner_kept(self):
        partner = self.env["res.partner"].search(
            [("name", "=", "OU sale: partner")]
        )
        self.assertEqual(len(partner), 1)
        ...


@openupgrade_test
@tagged("-at_install", "post_install")
class TestSaleMigrationPost(TransactionCase):
    def test_translations(self):
        ...
```

- `@openupgrade_test` adds the `openupgrade` tag and, unless you tag it
  otherwise, `at_install`: the test runs right after the module is loaded,
  after its post-migration and before any end-migration. What an
  end-migration, a later module or the translations do is tested in a
  `post_install` class.
- Name the file `test_<module>_migration.py` and the class
  `Test<Module>Migration`.
- Find the records of the data file first and assert that they exist: a
  search that finds nothing makes every loop over it pass.
- Assert the value the migration must give, written out, not a value read
  back from the same column. For a field you precomputed with SQL, assert
  the value the compute of `<version>` gives for that record.
- One test per verdict `DONE` where you can, named after it.
- Odoo deletes the records that `<version>` no longer defines once all
  modules are loaded (`_process_end` in `odoo/modules/loading.py`):
  `at_install` tests still see them, `post_install` tests do not.

# Prove the test

A test that passes without your scripts proves nothing. Run the migration
once with the scripts of the module removed (or with only the step under
test removed): each test of a `DONE` step must fail. Write down which
tests failed in that run: it goes in the PR text.

Tests that pass with and without the scripts check something the ORM does
anyway. Keep them only if they guard against a regression and say so in
their docstring.
