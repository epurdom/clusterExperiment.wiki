## Before merging release into master:

* compile vignette
* update NEWS 
* bump up version in DESCRIPTION
* Run `document()` to make sure .Rmd files are up-to-date
* merge in changes on svn devel branch (e.g. if bioconductor bumps up version in DESCRIPTION file )

## Once merged into master:

* in git hub edit the release page
* **Davide/Elizabeth: add in updated git code**
* cherry-pick commit to svn branch
* push devel branch to svn

The first time the repository was linked to svn, the above git code was not used. Instead the following code was used to link up the svn devel branch to the existing master (as suggested by wjiang2 at fhcrc.org):

```
bash update_remotes.sh
git checkout devel
git rebase	
git log #to get the git-svn starting point commit
git checkout master
git merge -s ours git_svn_starting_point_commit_id #won't do anything but interconnect git and git-svn branches so they are not totally different
git checkout devel
git merge --squash master
git commit -am "comments"
git svn dcommit
```