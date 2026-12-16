`<previous>` and `<version>` are the two versions (`19.0`, `20.0`),
`<module>` the module, `<ou>` the clone of OCA/OpenUpgrade. The commands
assume an `odoo` command of each version (a Docker image, the OCA CI image,
or `odoo-bin` of a checkout); adapt the paths, never the flags.

# Build the start database

The start database is a database of `<previous>` with the module, its
dependencies and demo data. Build it once, keep it as a template, and start
every run from a fresh copy: a failed run leaves the database in a state no
second run can be trusted on.

1. Install the module with demo data. From 19.0 on, Odoo loads demo data
   only with `--with-demo`:

   ```
   odoo -d tpl_<module> -i <module> --with-demo --stop-after-init
   odoo -d tpl_<module> --load-language=fr_FR --stop-after-init
   ```

   The second language is what the CI database has too; it shows the
   scripts that forget the translations of a field.
2. Keep the attachments in the database, as the CI does, so that a copy of
   the database is complete:

   ```
   odoo shell -d tpl_<module> <<EOF
   env['ir.config_parameter'].set_param('ir_attachment.location', 'db')
   env['ir.attachment'].force_storage()
   env.cr.commit()
   EOF
   ```

   (`set_param` is the API of 19.0, where this runs.)
3. List what got installed: `SELECT name FROM ir_module_module WHERE state
   = 'installed' ORDER BY name`. The `auto_install` modules that came along
   are part of the test too.
4. Copy it for each run: `createdb -T tpl_<module> run_<n>` (no session may
   be open on the template), or `pg_dump -Fc` once and `pg_restore` each
   time.

With Docker, keep `/var/lib/odoo` (the filestore) on a volume that the
user of the image can write (`docker run --rm <image> id` shows it): each
step
above runs in a container of its own. Judge an install by its log and the
module states, not by its exit code: an install that logs an error can
still exit 0.

Then run the migration once with no script of yours, as in the next
section, with the data files of the other modules. Write down where it
stops, the errors and the failed tests: that is the first list of work,
and the reference that shows which failures are not yours. The data files
and tests of other modules are written for the CI database, which has
every module: on a template with few modules some of them fail. They fail
the same way with and without your scripts; say so in the PR text.

# Run the migration

1. Run the data files with `<previous>`. Each `tests/data_*_migration.py`
   is a script for `odoo shell`, and ends with `env.cr.commit()`:

   ```
   tests=<ou>/openupgrade_scripts/scripts/<module>/tests
   odoo shell -d run_<n> < $tests/data_<module>_migration.py
   ```

   Run the data file of every installed module that has one, in the order
   of their names, as the CI does: they share the database.
2. Migrate with `<version>`. The addons path holds the Odoo addons and the
   root of `<ou>`; `openupgrade_framework` sets the upgrade path to
   `openupgrade_scripts/scripts` by itself:

   ```
   odoo -d run_<n> \
       --addons-path=<odoo>/addons,<odoo>/odoo/addons,<ou> \
       --load=base,web,openupgrade_framework \
       --update=all --stop-after-init \
       --test-enable --test-tags openupgrade \
       --log-handler odoo.models.unlink:WARNING \
       --logfile=run_<n>.log
   ```

   On a database with demo data, the framework turns the demo flag of every
   module off before the run (`module_graph.py` of `openupgrade_framework`):
   the demo records of `<previous>` stay and are migrated, and `<version>`
   loads no demo data of its own, as on a real database. With
   `OPENUPGRADE_USE_DEMO=yes` the flag stays, and `<version>` loads its demo
   data on top of the migrated records, which blurs what the migration did.
   The CI sets the variable, but it has turned the flag off before, so there
   it changes nothing.
3. Keep the exit code and the log of each run. Read the log as the next
   sections say, never only its tail.

While you work on one script you may rerun only `--update=<module>` on a
copy taken right after a failure, to save time. The result that counts is
a full run from a fresh copy of the template.

Before the hand-over, run every module of the PR together in one run, on
one template that has them all.

# Run it as the CI does

The test that a reviewer sees is `.github/workflows/test-migration.yml` of
the branch the PR is based on. Read it there: it changes during a series
(Docker images, PostgreSQL version). What it does, in order:

1. Restores `<previous>.psql` from the `databases` release of
   OCA/OpenUpgrade and sets `demo=False` on every module. The database is
   built by `generate-testdb.yml`: every module of `<previous>` but
   `test_*` and `hw_*`, attachments in the database, French loaded, and no
   `--with-demo`, so no demo data from 19.0 on.
2. Runs every `openupgrade_scripts/scripts/*/tests/data*.py` with the
   `odoo shell` of `<previous>`.
3. Reads the coverage file: the modules marked `Done`, `Partial` or
   `Nothing to do` (themes left out) are the ones it updates. Every other
   module is set to `uninstalled` in the database first.
4. Runs `<version>` with `--load=base,web,openupgrade_framework
   --test-enable --test-tags openupgrade --update=<those modules>`, and
   `OPENUPGRADE_USE_DEMO=yes`.

Do the same locally before the hand-over: download the database, take the
shell lines that compute the module lists and the flags of the `odoo` call
(`--without-demo=<modules>` included) from the workflow itself, and run
them on a copy. Run it twice, with and without your commit: the failures of
other modules are the same in both, and only that comparison shows it.
`pg_restore` from a client newer than the server stops on one setting it
does not know (`transaction_timeout`) and restores the rest: that error is
harmless. Three consequences:

- the data file cannot use demo records: it creates what it needs;
- a dependency, or an `auto_install` module, without a status is
  uninstalled and then reinstalled by `<version>` on top of its old tables;
  if that breaks, the PR must mark it (see
  [What a PR covers](coordination.md#what-a-pr-covers));
- the data files of other modules run too, and can fail on your changes.

# Read the log

After every run, look for these, in this order:

- `Traceback`, `CRITICAL` and the first `ERROR`: a run that stops does so
  at the first one; the module being loaded is in the lines above it.
- The test summary of `odoo.tests.result` (`N failed, M error(s) of K
  tests`). A run with no test line ran no test: check `--test-tags` and the
  decorator of the test class.
- `Some modules have inconsistent states`: a module stayed `to upgrade` or
  `to install`. Usually a module of `<previous>` that does not exist in
  `<version>` and has no `apriori.py` entry (see
  [Renamed and merged modules](modules.md#renamed-and-merged-modules)).
- `Missing not-null constraint on <model>.<field>`: a required field that
  some rows leave empty. Yours to fill if the model is yours.
- The computation of a stored field over a whole table (`Prepare
  computation of`, or a long gap in the timestamps while one module
  loads): a candidate for filling it with SQL in the pre-migration.
- `Can't render custom view`: a view that does not apply any more; list it
  in the PR text when it belongs to the module.
- The module list after the run: `SELECT name, state FROM
  ir_module_module WHERE state NOT IN ('installed', 'uninstalled',
  'uninstallable')` returns nothing, and the modules newly installed by the
  run are the ones you expect.

[Log lines that are expected](traps.md#log-lines-that-are-expected) lists
the ones that are not yours.

# Check that the scripts are idempotent

A migration is run again after a crash, and a script can be run twice by
an administrator. Run every script of the module a second time on the
migrated database, with the `odoo shell` of `<version>`, started with the
same addons path and `--load=base,web,openupgrade_framework` as the
migration. Without the framework there is no upgrade path, and
`load_data` cannot find `noupdate_changes.xml`:

```
odoo shell -d run_<n> --addons-path=<odoo>/addons,<odoo>/odoo/addons,<ou> \
    --load=base,web,openupgrade_framework
```

```python
import importlib.util

path = "<ou>/openupgrade_scripts/scripts/<module>/<dir>/post-migration.py"
spec = importlib.util.spec_from_file_location("again", path)
script = importlib.util.module_from_spec(spec)
spec.loader.exec_module(script)
script.migrate(env.cr, "<installed version in previous>")
env.cr.commit()
```

The version argument must not be empty, or the `openupgrade.migrate`
decorator skips the function. Run `pre-`, `post-` and `end-` in that order.
Before and after, take the numbers the scripts change: counts per value of
each field written, the rows of the tables created, the XML ids moved, with
your own SQL (`logged_query` logs the rows only at `DEBUG`). They must be
the same, and nothing may fail.
