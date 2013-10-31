##Creating a new patch
Clone git repo of module into a clean Drupal installation.
Create a new branch
```
git checkout -b <branch name>
```
Make change in code.
Commit changes
git commit -am "fix"
Create Patch file
 git diff 7.x-1.x <new branch name> > 974338-node-notify-mailalert-17.patch
patch file name format : <issue#>-<description>-<comment#>.patch

##APPLY PATCH
```
git apply <path file>
```