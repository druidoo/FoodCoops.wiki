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

You can use this task list as guide on things we need to keep an eye for during the migration: https://github.com/OCA/maintainer-tools/wiki/Migration-to-version-12.0#tasks-to-do-in-the-migration. Like the version bump to `12.0.1.0.0` or the fact that odoo now returns Python date/datetime objects instead of just strings for date/datetime fields.

On top of this changes we'll also be checking for PEP8. So I recommend you install the appropiate extension to your IDE. Personally, I use SublimeText3 with SublimeLinter and SublimeLinter-pycodestyle extensions.

### PR

As a result we should have a branch based on 12.0 with the complete commit history of the migrated module + your new migration commits.

Create a PR to 12.0, so we can review. Automated tests will be run.
