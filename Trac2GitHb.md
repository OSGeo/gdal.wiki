# OSGeo Trac to GitHub migration

## Possible Workflows

One of major challenges is to update commit messages during import.
Both options discused below would require commit message rewriting, and possibly
ticket/issue comments updating to minimise confusions in future.

For example:

* SVN commit says "Fixes rXXXX" it would be great to have it "Fixes SVN rXXXXX, sha YYYYYYYYYYYYYYY"
* Add reference between Trac ticket number and GitHub issue number: #N to become "previously Trac #N, GitHub #M"

### 1. Clean target GitHub repository

Export Trac/SVN to clean GitHub repository

0. Freeze SVN, Trac and GitHub completely!
1. Current OSGeo/gdal would move to OSGeo/gdal-old-mirror-dont-use-it
2. Locally, create intermediate database with new GitHub Issues (meta)data generated from Tickets
3. Locally, use the database to modify commit messages to refer to update references to Tickets/Issues
4. Import source from the modified local repository.
5. Import Tickets to Issues from the intermediate database of GitHub Issues
  * GitHub/GitHub API does not allow to force ticket numbers, they are assigned automatically.
  * No problem as long as import is sequential according to Trac numbers: Trac #1 imported first, gets GitHub #1, etc.
6. Import open PRs from OSGeo/gdal-old-mirror-dont-use-it could be re-imported to gdal, getting new numbers
  * Document in README: SVN/Trac history from #1-#N, GitHub-only history starts at #M
  * Challenge: What to do with all closed PRs?  Leave unimported to remain in OSGeo/gdal-old-mirror-dont-use-it

Pros:

* On a clean repo, we should be able to map Trac #XXXX to GH #XXXX

Cons:

* Preserves everything, but at the sake of possible confusion regarding the history of (current) PRs.

### 2. OSGeo/gdal target

Export to current semi-active OSGeo/gdal

0. Steps 0-3 as in the workflow 1.
   * Generated Tickets database assigns new Issues numbers counting the last one at GitHub: Trac #N to GH #M, then #N+1 -> #M+1, etc.
4. Import source - HOW? 
   * Challenge: How to push all locally commits to GitHub where source code already exists in the repo?
5. Modify GitHub issues adding backward reference (URL) to Trac ticket
6. Go through Trac issues and update Trac tickets adding forward reference (URL) to GH issue
   * Example: [The small screenshot below "1. Run migration part #2"](https://blogs.harvard.edu/rprasad/2014/07/10/moving-from-redmine-to-github-issues/)
   * Assumes GDAL Trac will remain online as archive, at least for a while, say 1-2 years/

Pros:

* Source is already there

Cons:

* Source is already there (sic!)
* Different Issue numbering might become confusing

## Use GitHub API

We will use GitHub API v3 features to perform the migration.

https://developer.github.com/v3/previews/

## Source Import

https://developer.github.com/v3/migration/source_imports/

* Very or no control on the imported content (commits history)
* Only allows to rewrite commits with mapped authors
* GitHub Importer will make the author information valid, but the author might not be correct.
* Your application can continue updating authors any time before you push new commits to the repository.

### Commit Messages

* No GitHub API to exit existing commits
* Local workflows only https://davidwalsh.name/update-git-commit-messages
* Append `[Trac import]` tag

## Tickets to Issues Import

https://developer.github.com/v3/issues/

* NOTE: some API features seem to be available for GitHub Apps
  * Does a custom import script need to register as an app?
* Any user with pull access to a repository can create an issue
* Issue owners and users with push access can edit an issue.
* Editable: title, body, assignee, state (open, closed), milestone, labels, assignees
* Labels, etc. https://developer.github.com/v3/issues/labels/
* Comments: https://developer.github.com/v3/repos/comments/

## Miscellaneous

* Is Git LFS required? Any files 100MB+?
