12.0 is an orphan branch, meaning that it's not continuing the history of 9.0. We'll start from scratch to keep it clean.

We don't want to migrate all the modules, but for the modules we do migrate, we want to keep the original commit history and authors.

To do this we use the OCA approach. We'll do something similar to what's described here: https://github.com/OCA/maintainer-tools/wiki/Migration-to-version-12.0


## Technical method to migrate a module from "9.0" to "12.0" branch

* `$MODULE`: the name of the module you want to migrate
* `$USER_ORG`: your GitHub login or organization name

So, first we'll copy the commit history from the 9.0 branch to 12.0

```
$ git clone https://github.com/druidoo/FoodCoops -b 12.0
$ git checkout -b 12.0-mig-$MODULE origin/12.0
$ git format-patch --keep-subject --stdout origin/12.0..origin/9.0 -- $MODULE | git am -3 --keep
```

**Troubleshooting**

Sometimes, when performing these operations, the process can hang due to conflicts on the patches being applied. One of the possible problems is because a patch removes entirely a file and git am is not able to resolve this. It ends with a message error: ...: patch does not apply.

If that's your case, you can add --ignore-whitespace at the end of the git am command for allowing the patch to be applied, although there will be still conflicts to be solved, but they will be doable through standard conflict resolution system. Starting from the previous situation, you will need to do:

```
git am --abort
git format-patch --keep-subject --stdout origin/12.0..origin/9.0 -- <module path> | git am -3 --keep --ignore-whitespace
# resolve conflicts (for example git rm <file>)
git add --all
git am --continue
```

### Code migration

After we have the module with all the commit history in our new branch, make the appropiate changes like moving the module from coop_addons/ to the root directory

`git mv coop_addons/<module> <module>`

And the actual migration commits. 
Use this format as the commit message: `[MIG] Migration to 12.0: <module name>`

You can use this task list as guide on things we need to keep an eye for during the migration: 

https://github.com/OCA/maintainer-tools/wiki/Migration-to-version-10.0#tasks-to-do-in-the-migration
https://github.com/OCA/maintainer-tools/wiki/Migration-to-version-11.0#tasks-to-do-in-the-migration
https://github.com/OCA/maintainer-tools/wiki/Migration-to-version-12.0#tasks-to-do-in-the-migration

Not every task applies in our case, but it might be good for you to read it.
Here's a list of things taken from those lists, that apply for this project:

- Bump module version to `12.0.1.0.0`

- Remove any possible migration script from previous version (located in folder `migration`, we probably don't have any)

- The first line `# -*- coding: utf-8 -*-` is not needed anymore in Python 3 if you save it in that encoding. You can use the following command to auto-delete it:

`find . -name "*.py" -exec sed -i "/#.*coding\: /d" {} \;`

- Convert Python 3 incompatible code. You can automate some things using 2to3 utility (bundled in most Linux distributions) with this command being on the module directory (it can require a later manual review for optimizing some sentences):

`2to3 -wnj4 --no-diffs .`

You can also check Python 3 compatibility and conversions guide by Odoo: https://github.com/odoo/odoo/blob/11.0/doc/python3.rst

- Migrate code to new ORM API if not yet.

- Replace openerp imports to odoo. You can use this command:

`find . -type f -name '*.py' | xargs sed -i 's/from openerp/from odoo/g'`

- Rename `__openerp__.py` to` __manifest__.py` if not yet renamed.

- Replace `select = True` by `index = True` on field definitions.

- Replace string selectors in XML by name (if possible) or other attribute selector or even another equivalent path/reference. For example, change `<group string="x" position="after">` by `<group name="x" position="after">`

- Remove <data> and </data> in xml files if there isn't an explicit `noupdate="1"`

- Replace the <openerp>/</openerp> tags in xml files by <odoo>/</odoo>.

- Remove `@api.one`. It's been deprecated. Replace it with an implicit `@api.multi` and `for rec in self:`.

- Change decorator of copy method def `copy(self):` from `@api.one` to `@api.multi`.

- `base.group_configuration` has been renamed to `base.group_system`.

- These security groups have changed its module from `base` to `sales_team`:

    - `base.group_sale_salesman` > `sales_team.group_sale_salesman`.
    - `base.group_sale_salesman_all_leads` > `sales_team.group_sale_salesman_all_leads`.
    - `base.group_sale_manager` > `sales_team.group_sale_manager`.

- Remove the use of workflows (they have disappeared in v11.0).

- All area configs have been merged on a general `res.config.settings` model, so you have to adapt your possible settings in your module.

- For v10 `ir.values` entries:

    - if they are for showing an option under "Print" or "Actions" dropdown menu, remove the record and just add a field `binding_model_id` on the ir.actions.act_window linked record. Add `binding_type = report` if the `ir.values` had `key2 = client_print_multi`.

    - if they are for having default values, use instead the model `ir.default`.

- If you use reports, report module has been split between `base` and `web`
    - Change all references of `ir.actions.report.xml` by `ir.actions.report`, as the model has been changed.
    - Replace t-call occurrences of base report templates:
        - `report.external_layout` > `web.external_layout`.
        - `report.external_layout_header`: No direct equivalent. You need to insert the changes inside `<div class="header o_clean_header">` element of the `web.external_layout_?` view, being `?` one of the available "themes" (background, boxed, clean and standard in core)
        - `report.external_layout_footer`: the same as above, but looking inside `<div class="footer o_background_footer">` element.
        - `report.html_container` > `web.html_container`.
        - `report.layout` > `web.report_layout`.
        - `report.minimal_layout` > `web.minimal_layout`.

- Update code to remove use of deprecated methods.

- Update code to take advantage of the new features.

- Do the changes you need to do for making the module work on the new version.


On top of this changes we'll also be checking for PEP8. So I recommend you install the appropiate extension to your IDE. Personally, I use SublimeText3 with SublimeLinter and SublimeLinter-pycodestyle extensions.

### PR

As a result we should have a branch based on 12.0 with the complete commit history of the migrated module + your new migration commits.

Create a PR to 12.0, so we can review. Automated tests will be run.
