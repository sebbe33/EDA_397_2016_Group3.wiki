# Git Workflow

## Master branch
The master branch contains the code available for external people. All code on this branch should be considered as being approved for external (but may be unofficial) release. Official releases will be tagged.

**Do not push to the master branch unless an official or unofficial release will be distributed.**

## Development branch
The development branch is the default branch. All code on this branch should be considered only available for developers. Automated tests in the project will run upon push to this branch - the code on this branch must pass the tests. **Code that causes any test to fail may not be push to this branch.**

## Feature branches
A feature branch should be created whenever work on a new feature begins. The feature branches are the main places where work will be conducted. To create a new feature branch: 

```````git checkout development```````

```````git pull -r```````

```````git checkout -b myFeatureBranch```````

```````git push -u origin myFeatureBranch```````

### Merging into the development branch
To merge a feature branch into the development branch, first pull the development branch:

```````git checkout development```````

```````git pull -r```````

Then merge your feature branch with the development branch:

```````git merge yourFeatureBranch -m "Some explanatory message" --no-ff ```````

```````git push```````

If you know that the merge is going to take a long time to fix: merge development into your feature branch, then merge your feature branch into development as described above.


## General commands
`git status ` see which files you have created/modified/deleted and whether they're in your staging area.

`git diff ` see the changes you have made since the last commit

`gitk ` open a GUI to view git history

`git add ` add files to your staging area. Using a `.` adds all files.

`git rm ` remove a file from git.

`git checkout branchName ` to switch branches

`git checkout --filepath ` to reset a file to its state in the latest commit

`git branch -a ` show all branches

`git commit -m "Your Message"` commit the files in your staging area. Using the `-a` flag is basically a substitute for `git add` and `git rm`, i.e. you don't have to add or remove files before you commit. However, the `-a` flag does not include new files, i.e. you have to do `git add` on new files 

