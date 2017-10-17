# **initial checkout**

esl-fetch-cds depends on Bio-Easel, which depends on easel, both of which are also at github. If you already have Bio-Easel installed on your system and in your PERL5LIB path, then you only need to do this:
```bash
   $ git clone https://github.com/nawrockie/esl-fetch-cds.git
```
Which will get you the stable master branch of esl-fetch-cds. To do development on that, checkout the develop branch:
```bash
   $ cd esl-fetch-cds
   $ git checkout develop
```

Else, if you don't already have a copy of Bio-Easel set up on your system, to clone a esl-fetch-cds repository for the first time, and get it set up:

```bash
   $ git clone https://github.com/nawrockie/esl-fetch-cds.git
   $ git clone https://github.com/nawrockie/Bio-Easel.git
   $ (cd Bio-Easel; mkdir src; cd src; git clone https://github.com/EddyRivasLab/easel.git easel)
```
and then build easel and Bio-Easel, as follows:
```bash
   $ cd Bio-Easel
   $ perl Makefile.PL
   $ make
   $ make test
```
and to set up your environment, if you use bash shell, add the following to your ~/.bashrc file:

```bash
export PERL5LIB="!PATH-TO-BIO-EASEL!/blib/lib:!PATH-TO-BIO-EASEL!/blib/arch:$PERL5LIB"
```
or if you use C shell, to your ~/.cshrc file:

```bash
setenv PERL5LIB "!PATH-TO-BIO-EASEL!/blib/lib:!PATH-TO-BIO-EASEL!/blib/arch:$PERL5LIB"
```
With the actual path to Bio-Easel in place of "!PATH-TO-BIO-EASEL!".

Then, source one of those files with
```bash
source ~/.bashrc
```
Or:
```bash
source ~/.cshrc
```
You're set up on the stable master branches for all three packages. To do any development, you need to work on the `develop` branch(es), generally by creating and merging feature branches.

To switch to develop branches:
```bash
   $ cd esl-fetch-cds
   $ git checkout develop
   $ cd ../Bio-Easel
   $ git checkout develop
   $ cd src/easel
   $ git checkout develop
```   

For information about our git workflow, read on.

# **git workflow**

esl-fetch-cds uses the popular git workflow that's often just called
"git flow". Go read the [2010 blog post by Vincent
Driessen](http://nvie.com/posts/a-successful-git-branching-model/)
that describes it. But we use it with the difference that 
we don't mind having feature branches on `origin`.

In what follows, first we'll give concise-ish examples of the flow for normal
development, making a release, and making a "hotfix". A summary of the
principles and rationale follows the examples. 

## **Normal development**

Generally, for any changes you make to our code, you will make on a
*feature* branch, off of `develop`. So first you create your branch:

```bash
   $ git checkout -b myfeature develop            
```

Now you work, for however long it takes. You can make commits on your
`myfeature` branch locally, and/or you can push your branch up to the
origin and commit there too, as you see fit.

When you're done, and you've tested your new feature, you merge it to
`develop` (using `--no-ff`, which makes sure a clean new commit object
gets created), and delete your feature branch:

```bash
   $ git checkout develop                     
   $ git merge --no-ff -m "Merges myfeature branch into develop" myfeature
   $ git branch -d myfeature
   $ git push origin --delete myfeature
   $ git push origin develop                  
```

### Small features: single commits can be made to `develop`

Alternatively, if you're sure your change is going to be a single
commit, you can work directly on the `develop` branch.

```bash
   $ git checkout develop                  
     # make your changes
   $ git commit
   $ git push origin develop               
```

### Big features: keeping up to date with `develop`

If your work on a feature is taking a long time (days, weeks...), and
if the `develop` trunk is accumulating changes you want, you might
want to periodically merge them in:

```bash 
   $ git checkout myfeature
   $ git merge --no-ff -m "Merges develop branch into myfeature branch" develop           
```

________________________________________________________________
## **Making a release**

To make a release, you're going to make a *release branch* of the
code, and of the Bio-Easel and easel repos if you made changes there as well.
You assign appropriate version numbers to each, test and
stabilize. When everything is ready, you merge to `master` and tag
that commit with the version number; then you also merge back to
`develop`, and delete the release branch.

For example, here's the git flow for a esl-fetch-cds release, depending on
Bio-Easel and easel. Suppose esl-fetch-cds is currently at 0.02, Bio-Easel is currently at
0.05 and easel is currently at 0.43. Suppose we decide this release will be esl-fetch-cds 0.1, and it does not
depend on any new features in Bio-Easel. esl-fetch-cds depends on Bio-Easel which itself depends on easel. Since there were no new features in Bio-Easel, it follows that there are not any new features in easel that esl-fetch-cds 0.1 depends on either, so we can use the last stable release of both Bio-Easel and easel. These will be the heads of the master Bio-Easel and easel git repos (which is what you should be using unless you made changes in Bio-Easel). To proceed, we first go over to Bio-Easel and just make a tag:

```bash
   $ cd Bio-Easel
   $ git checkout master
   $ git tag -a -m "Tags Bio-Easel 0.05 for esl-fetch-cds-0.1 release" esl-fetch-cds-0.1
   $ git push origin esl-fetch-cds-0.1
```
We do not have to make a tag in easel, it will already have a tag from when we made the Bio-Easel-0.05 release indicating the version that Bio-Easel-0.5 depends on. Then go over and make a new release from esl-fetch-cds's `develop` branch:

```bash 
   $ cd esl-fetch-cds
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.1 develop
     # change version numbers to 0.1 in the esl-fetch-cds.pl script and the 00NOTES.txt file
   $ git commit -a -m "Version number bumped to 0.1"
     # do and commit any other work needed to test/stabilize esl-fetch-cds release.
```
When you're finished merge the esl-fetch-cds release branch as follows:

```bash 
   $ git checkout master
   $ git merge --no-ff -m "Merges release-0.1 branch into master" release-0.1
   $ git tag -a -m "Tags 0.1 release" 0.1
   $ git push origin 0.1
      # Now merge release branch back to develop...
   $ git checkout develop
   $ git merge --no-ff -m "Merges release-0.1 branch into develop" release-0.1
   $ git push
   $ git branch -d release-0.1
   $ git push origin --delete release-0.1 
```

Alternatively, what if our new release depends on some new features in Bio-Easel that themselves depend on some new features in easel. In this case, we need to make a new esl-fetch-cds 0.1 release and a new Bio-Easel 0.06 release and easel-0.44 release. You'll want to check with Easel developers before doing this though. In particular you want to ask them if all code in the 'develop' branch is ready to be released. If all Easel developers respond that it's okay to proceed with the release: (A third possible scenario in which new features in Bio-Easel but not in easel are required is explained below.)

```bash
   $ cd Bio-Easel/src/easel
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.44 develop
     # change version numbers to 0.44; also dates, copyrights
   $ git commit -a -m "Version number bumped to 0.44"
     # do and commit any other work needed to test/stabilize easel release
   $ cd ../../../Bio-Easel
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.06 develop
     # change version numbers to 0.06; also dates, copyrights
     # list of files with versions and dates and copyrights is in Bio-Easel/dev-README
   $ git commit -a -m "Version number bumped to 0.06"
     # do and commit any other work needed to test/stabilize Bio-Easel release
```
then go over and make the esl-fetch-cds release as explained above in the example that bundled stable esl-fetch-cds 0.1 and Bio-Easel 0.05.

When the release is ready we need to merge the easel and Bio-Easel release branches:

```bash 
   $ cd Bio-Easel/src/easel
   $ git checkout master
   $ git merge --no-ff -m "Merges release-0.44 branch into master" release-0.44
   $ git tag -a -m "Tags Easel 0.44 release"
   $ git push origin 0.44
   $ git tag -a -m "Tags Easel 0.44 for Bio-Easel-0.06 release" Bio-Easel-0.06    # This records that Bio-Easel-0.06 depends on Easel 0.44
   $ git push origin Bio-Easel-0.06
   $ git push
   $ cd ../../../Bio-Easel
   $ git checkout master
   $ git merge --no-ff -m "Merges release-0.06 branch into master" release-0.06
   $ git tag -a -m "Tags Bio-Easel 0.06 release"
   $ git push origin 0.06
   $ git tag -a -m "Tags Bio-Easel-0.06 release for esl-fetch-cds-0.1 release" esl-fetch-cds-0.1 # This records that esl-fetch-cds-0.1 depends on Bio-Easel-0.06
   $ git push origin esl-fetch-cds-0.1
   $ git push
```

and finally, we do the same pattern on esl-fetch-cds itself (see above 'When you're finished merge the esl-fetch-cds release branch as follows').

A third possible scenario is if the esl-fetch-cds release depends on new features in Bio-Easel, but those new features in Bio-Easel *do not* depend on new features in easel. In this case, follow the above steps starting at: "Alternatively, what if our new release depends on some new features...", but skip all steps that take place in the Bio-Easel/src/easel directory.

Dependencies always have a tag for their own release (Bio-Easel-0.06), and may have additional tags for packages that depend on them (esl-fetch-cds 0.1 bundles Bio-Easel-0.06? Then there's a esl-fetch-cds-0.1 tag pointing to that Bio-Easel commit object).
________________________________________________________________
## **Fixing bugs: "hotfix" branches**

If you need to fix a critical bug and make a new release immediately,
you create a `hotfix` release with an updated version number, and the
hotfix release is named accordingly: for example, if we screwed up
esl-fetch-cds 0.03, `hotfix-0.04` is the updated 0.04 release.

A hotfix branch comes off `master`, but otherwise is much like a
release branch.

```bash 
   $ cd esl-fetch-cds
   $ git checkout -b hotfix-0.04 master                 
     # update esl-fetch-cds.pl and 00NOTES.txt to version 0.04
   $ git commit -a -m "Version number bumped to 0.04"
```

Now you fix the bug(s), in one or more commits. When you're done, the
finishing procedure is just like a release:

```bash 
    $ git checkout master              
    $ git merge --no-ff -m "Merges hotfix-0.04 branch into master" hotfix-0.04
    $ git push
    $ git tag -a -m "Tags 0.04 release" 0.04
    $ git push origin 0.04
    $ git checkout develop              
    $ git merge --no-ff -m "Merges hotfix-0.04 branch into develop" hotfix-0.04
    $ git push
    $ git branch -d hotfix-0.04
```

And make a tag in Bio-Easel

```bash
   $ cd Bio-Easel
   $ git checkout master
   $ git tag -a -m "Tags Bio-Easel-0.05 for dnaorg_scripts-0.04 release" dnaorg_scripts-0.04
   $ git push origin dnaorg_scripts-0.04
```

________________________________________________________________
________________________________________________________________
## **Summary of main principles**

There are two long-lived esl-fetch-cds branches: `origin/master`, and `origin/develop`. All other branches
have limited lifetimes.

`master` is stable.  Every commit object on `master` is a tagged
release, and vice versa.

`develop` is for ongoing development destined to be in the next
release. `develop` should be in a _close-to-release_ state. Another
package (e.g. esl-fetch-cds) may need to create a release of a downstream
dependency (e.g. Bio-Easel) at short notice. Therefore, commit objects on
`develop` are either small features in a single commit, or a merge of
a finished feature branch.

We make a *feature branch* off `develop` for any nontrivial new work --
anything that you aren't sure will be a single commit on `develop`. A
feature branch:
 * comes from `develop`
 * is named anything informative (except `master`, `develop`, `hotfix-*` or `release-*`)
 * is merged back to `develop` (and deleted) when you're done
 * is deleted once merged

We make a *release branch* off `develop` when we're making a release.
A release branch:
 * comes from `develop`
 * is named `release-<version>`, such as `release-1.2`
 * first commit on the hotfix branch consists of bumping version/date/copyright
 * is merged to `master` when you're done, and that new commit gets
   tagged as a release
 * is then merged back to `develop` too
 * is deleted once merged

We make a *hotfix branch* off `master` for a critical immediate fix to
the current release. A hotfix branch:
 * comes from `master`
 * is named `hotfix-<version>`, such as `hotfix-1.2.1`
 * first commit on the hotfix branch consists of bumping version/date/copyright
 * is merged back to `master` when you're done, and that new commit
   object gets tagged as a release.
 * is then merged back to `develop` too
 * is deleted once merged

-------------------------
The text above was borrowed and modified with permission from Sean Eddy, from the HMMER github repository.
