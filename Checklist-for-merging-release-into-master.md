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

The first time the repository was linked to svn, the above git code was not used. Instead the following code was used to link up the svn devel branch to the existing master:

* **Davide add describing merge step**
