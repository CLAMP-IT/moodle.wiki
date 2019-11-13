Updating STABLE and PACKAGE branches
------------------------------------

This example assumes upgrading from Moodle 3.5.2 to 3.5.3. Origin is
assumed to be `/home/git/moodle`. All the work must be done in a local
integration repository. This first set of commands creates the betas.

*A note on LAE version numbers: the LAE major version number corresponds
to the Moodle release major number, while the patch corresponds to
Moodle minor version. The LAE minor version number is reserved for a
situation in which we need to bump versions in between official Moodle
releases. We increment independently of the Moodle release numbers.*

Stable branch:

1.  `git fetch origin` (get updated core branches)
2.  `git checkout LAE_35_STABLE` (current stable branch with core hacks
    only, should correspond to LAE 15.0.2).
3.  `git checkout -b LAE_1503_STABLE` (create new integration branch
    named after version number, so `LAE_1503` would be LAE 15.0.3)
4.  Revert any CLAMP-specific changes which have been superseded by
    incoming core changes (check Redmine and `#integration` in Slack).
5.  `git merge v3.5.3` (merge in new core code)
6.  At this point integrate any CLAMP-specific fixes via cherry-pick.
    (We do not rebase because historically they don’t work well with
    subtree merges)
    1.  Look for changes in Redmine issues with their target instance
        set to the new release.
7.  Update the readme file. Sample find/replaces in vim:
    `:%s/x.y.z/x.y.z+1/g` for core and for the LAE.
8.  Test.
    1.  Just push to Travis (github)
    2.  PHPUnit. There are some known errors
        1.  core\_ddl\_testcase::test\_row\_size\_limits
        2.  core\_dml\_testcase::test\_unique\_index\_collation\_trouble
        3.  core\_dml\_testcase::test\_sql\_binary\_equal
        4.  Problem detected in environment
            (custom\_check:unsupported\_db\_table\_row\_format)

Package branch:

1.  `git checkout -b LAE_1503_PACKAGE LAE_35_PACKAGE` (create new
    PACKAGE integration branch — includes contrib modules)
2.  `git merge LAE_1503_STABLE` (merge stable integration branch into
    the new contrib integration branch)
3.  Pull in new subtree contrib code
4.  Update the manifest (the section in \`LAE\_readme.md\` describing
    the contrib modules) if needed
5.  Test (see above)

NOTE: If you get permissions errors while pushing back to origin, you
may need someone with sudo to chown -R /home/git/moodle to git:clamp

### Sanity check: Diff some diffs to confirm your work

The following indicates that our upgrade has accomplished the same thing
as core’s except that we have also changed the LAE\_readme.md file.

    diff <(git diff LAE_35_STABLE...LAE_1503_STABLE --numstat) <(git diff v3.5.2...v3.5.3 --numstat)
    1d0
    <  LAE_readme.md                                      | 14 ++++--
    22c21
    <  21 files changed, 172 insertions(+), 61 deletions(-)
    ---
    >  20 files changed, 163 insertions(+), 56 deletions(-)

For the package branches you should also see any changes we made to
contrib modules, if any:

    diff <(git diff LAE_35_PACKAGE...LAE_1503_PACKAGE --numstat) <(git diff v3.5.2...v3.5.3 --numstat)
    1d0
    < 9 5   LAE_readme.md
    20,50d18
    < 36    0   report/customsql/README.txt
    < 94    0   report/customsql/addcategory.php
    < 76    0   report/customsql/categoryadd_form.php
    < 67    0   report/customsql/categorydelete.php
    < 58    0   report/customsql/classes/event/query_deleted.php

Once we’re satisfied with the code we tag and push to origin.

1.  `git checkout LAE_5xx`
2.  `git tag -a v2.5.x-LAE5.x.x-base -m 'Moodle 2.5.x-LAEx.y.z [No plugins]'`
    (tag stable release, no contrib plugins)
3.  `git checkout LAE_25_STABLE`
4.  `git merge LAE_5xx`
5.  `git push origin LAE_25_STABLE` (push stable, no contrib to origin)
6.  `git push origin v2.5.x-LAE5.x.x-base` (tag to origin)
7.  `git branch -d LAE_5xx` (cleanup dev branch locally)
8.  `git push origin :LAE_5xx` (if needed, to cleanup dev branch in
    origin)
9.  `git checkout LAE_5xx_PACKAGE`
10. `git merge v2.5.x-LAE5.x.x-base` (might be up-to-date)
11. `git tag -a v2.5.x-LAE5.x.x -m 'Moodle 2.5.x-LAEx.y.z'` (tag stable
    release, contrib plugins)
12. `git checkout LAE_25_PACKAGE`
13. `git merge LAE_5xx_PACKAGE`
14. `git push origin LAE_25_PACKAGE` (push stable, contrib to origin)
15. `git push origin v2.5.x-LAE5.x.x` (tag to origin)
16. `git branch -d LAE_5xx_PACKAGE` (cleanup dev branch locally)
17. `git push origin :LAE_5xx_PACKAGE` (as needed, to cleanup dev branch
    in origin)
18. `git checkout LAE_25_STABLE` (reset to stable for the next time)

Once this is done we update github, running these commands from
`/home/git/moodle`:

1.  `git push github LAE_25_STABLE`
2.  `git push github LAE_25_PACKAGE`
3.  `git push github v2.5.x-LAE5.x.x-base`
4.  `git push github v2.5.x-LAE5.x.x`

Note that beginning in January 2016 we stopped pushing core code to
github.

Adding a new module to a PACKAGE branch
---------------------------------------

1.  Add the remote (naming it something like gradereport\_laeuser)
2.  Fetch the remote, then…
3.  `git subtree add --squash --prefix=grade/report/laeuser gradereport_laeuser 7f9dedcdcf757ef82bfdc7db89f62c7c67559fa9`

Updating a module on a PACKAGE branch
-------------------------------------

1.  `git remote add [package-name] [package-url]`
2.  `git fetch [remote-name]`
3.  `git subtree pull --squash --prefix=[path] [remote-name] [ref]`

For example,

1.  `git remote add filtered_course_list git`github.com:CLAMP-IT/moodle-blocks\_filtered\_course\_list@
2.  `git fetch filtered_course_list`
3.  `git subtree pull --squash --prefix=blocks/filtered_course_list filtered_course_list v4.2.1`

Caveats
-------

Early versions of git subtree reacted poorly to rebasing. Please avoid
rebasing if at all possible.

Helpful script for tagging and pushing
--------------------------------------

    git push origin LAE_34_STABLE
    git push origin LAE_34_PACKAGE
    git push github LAE_34_STABLE
    git push github LAE_34_PACKAGE
    git push origin v3.4.3-LAE14.0.2-base
    git push github v3.4.3-LAE14.0.2-base
    git push origin v3.4.3-LAE14.0.2
    git push github v3.4.3-LAE14.0.2
    git push origin :LAE_1402
    git push github :LAE_1402
    git push origin :LAE_1402_PACKAGE
    git push github :LAE_1402_PACKAGE

    git tag -a v3.4.3-LAE14.0.2-base -m 'Moodle v3.4.3-LAE14.0.2 [No plugins]'
    git tag -a v3.4.3-LAE14.0.2 -m 'Moodle v3.4.3-LAE14.0.2'
