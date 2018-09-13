
    On your computer, move the file you'd like to upload to GitHub into the local directory that was created when you cloned the repository.

    Open Terminal.

    Change the current working directory to your local repository.

   **Before we start pushing our changes we need to get the master branch changes , merge and resolve merge conflicts. And then commit your changes.**

    To merge changes:

    from your local branch: `git pull origin master`

    from your local branch :  git merge master

    The changes will be the changes to commit (which appear in green), changes to be committed (appear in red) and untracked files.

 The merge conflict files and folders appear in blue color..Go to each file and resolve conflicts..

    Stage the file for commit to your local repository.

    `git add <filename.js>`

    # Adds the file to your local repository and stages it for commit. To unstage a file, use 'git reset HEAD YOUR-FILE'.

    Commit the file that you've staged in your local repository.

    `git commit -m "Add existing file"`

    # Commits the tracked changes and prepares them to be pushed to a remote repository. To remove this commit and modify the file, use 'git reset --soft HEAD~1' and commit and add the file again.

    Push the changes in your local repository to GitHub.

    `git push origin your-branch`

    # Pushes the changes in your local repository up to the remote repository you specified as the origin

