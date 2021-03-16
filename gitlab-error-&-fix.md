### 1. How to check the remote URL of git repository
> git remote show origin  


### 2. How to create .gitignore file 

======== In Windows ==========

    Open Notepad.
    Add the contents of your gitignore file.
    Click "Save as" and select "all files".
    Save as .gitignore.
==============================

Then git add and git commit and git push origin master


### 3. How to revert the latest n-commit

Clean way which I found useful

> git revert --no-commit HEAD~3..

This command reverts last 3 commits with only one commit.


### 4. How to undo the latest commit 
> git reset HEAD~