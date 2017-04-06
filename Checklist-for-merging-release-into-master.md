# Basic steps:

We use gitflow to manage our branches, along with a devel branch for connecting to bioconductor. This implies all changes are done on the `develop` branch. When these changes are stable to make a new release, follow the following strategy (note, this assumes pushing to development branch of bioconductor, and not a bug fix on current release in bioconductor):

* Make release branch from develop branch with name corresponding to version *that it will be in bioconductor*
* Make final changes/checks on release branch (see below)
* Cherry pick from release to devel (see below)
* Merge release into `develop` and `master` branch using gitflow, and assign tag giving version. If this is being submitted *right* before a bioconductor update (i.e. less than 1 month) then bioconductor will bump up the number, so give the tag (and git release page) the number that it WILL be in the new bioconductor package so that they match. (of course the DESCRIPTION file is changed by bioconductor, so don't do it there).
* In git hub edit the release page
* In `develop` branch, start a xxx.xx-9001 version to match new version number

## To Do On Release Branch:
The following checks and changes should be made on a release branch before merging into master or bioconductor:

* update NEWS 
* bump up version in DESCRIPTION. This should match what will go into bioConductor, not current trajectory. So if bioconductor has bumped up from 1.1.xx to 1.2.0, then release should be 1.2.1, not 1.1.78 or whatever. 
* Run `document()` to make sure .Rmd files are up-to-date. Sometimes this requires commenting out the classUnion definitions in AllClasses.R, which then needs to be uncommented after successful run of `document()`
* Do check on clusterMany under 'tests/checkClusterMany' to make sure clustering hasn't changed, e.g.
<pre>
#in the tests/checkClusterMany folder:
nohup RScript clusterManyTest.R releaseCheck
</pre>
(`releaseCheck` can be any tag desired). The output should be in `releaseCheck_x.xx.x.Rout` (where x.xx.x is the version number). At the top, look for text like the following:
<pre>
Results for test of 0.99.4 
-------------------
Running clusterMany...done.Current Version: 0.99.4 
User-given tag: releaseCheck 
Compare releaseCheck_0.99.4.txt to fixed version ( fixedClusterManyResult.txt ) :
Are all entries the same?
 Yes 
-------------------
</pre>
If all entries are not the same, then there is clearly a problem. The results of the clustering with this version can be found in the file `releaseCheck_x.xx.x.txt` if that is helpful for debugging. Note that the above call uses `load_all` in `devtools`, rather than the installed library so as to be current to the existing code. 
* Push the above to git repository and make sure no errors in TravisCI
* Check the log of TravisCI to review WARNINGS or NOTES (which would not cause a failed result in TravisCI)
* Install release version of R and compile vignette:
<pre>
#in vignette folder:
rmarkdown::render("clusterExperimentTutorial.Rmd")
</pre>


## To merge into bioc on devel branch:

Adapted from https://www.bioconductor.org/developers/how-to/git-mirrors/

First you want to clone a new copy somewhere else, so that if (when!) you make mistakes you can just delete it and try again:

<pre>
git clone git@github.com:epurdom/clusterExperiment.git
cd clusterExperiment
curl -O https://raw.githubusercontent.com/Bioconductor/mirror/master/update_remotes.sh
bash update_remotes.sh
</pre>
This creates a new copy and sets up the connection to the devel (Bioconductor) branch.

Now we create a temporary branch that will linearize the history from the last bioconductor commit and the end of the release. The new branch will be "tempRelease". If you want YYY through the end of "release/x.x.x", you create a temporary branch where you will linearize the history between YYY and and the end of release

<pre>
git checkout release/x.x.x
git checkout -b tempRelease release/x.x.x
git rebase YYY
</pre>

There are likely to be conflicts (e.g. in NEWS) that need to be resolved. But once you finish it, your history should be completely linear up to YYY

Now you will cherry-pick those commits to the devel branch. Because we have linearized the history, this will now be (hopefully!) easy.

The basic idea is:
<pre>
git checkout devel
git pull
git cherry-pick AAA^..BBB
# Fix any conflicts that arise, then run
git cherry-pick --continue
# both of these commands should now work without error
git svn info
git svn rebase

# You should now be able to commit to SVN with
git svn dcommit
</pre>

Possible problems: 
* If one of the commits is a merge, it may be a problem (or may only be a problem if merge is first). Need to abort the cherry pick. 
* AAA..BBB will NOT include AAA. Need to have AAA^
* If not consecutive commits, then need to repeat this entire thing
* Best practice: no merges into release except for the creation, which is not merge. And no merges in master!
* If conflict (probably in DESCRIPTION) then change the file. Then
<pre>
git add DESCRIPTION
git cherry-pick --continue
</pre>

## Setting up svn the first time:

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