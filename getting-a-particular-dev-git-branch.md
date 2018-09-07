While you are on any branch master or krishna or feature1 etc...if you do git pull it will fetch plus merge, if you git checkout it just gets the copy of it to your local branch.

To fetch the list of git branches including dev type : `git branch -a`

  remotes/origin/bugfix/mock-api
  remotes/origin/feature/login-changes


To get a specific dev branch to test:

`git pull origin <dev branch name>`

e.g. `git pull origin feature/login-changes`



commit all your changes:

git add -A

git status:

This will list files that are changed but not committed, and files that are changed, staged  but not committed.


git reset:

unstage all the changes which were staged to commit


Now if you want to stage only one file for commit among multiple:

git add src/karma.conf.js

type git status every time to know what files are ready for commit

git stash save:

to save all the files

git stash list:

to list all the stash changes


to git pop changes onto another branch:

git stash save
git branch xxx HEAD??? may be not required
git checkout xxx
git stash pop

