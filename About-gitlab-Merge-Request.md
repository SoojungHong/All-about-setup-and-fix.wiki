### Gitlab merge request is when you add code changes to master branch. 

For creating merge request, you first have changes in different branch than master branch. 

How to create different branch is following. 
> git checkout -b <new-branch-name> 

At the point, you are already in different branch and you can check which branch you are in by following
> git branch 

Your current branch is highlighted with * and green color. 

Do your modification and commit changes like following.
> git add .
> git commit -m "description"
> git push origin my-branch-name 

After this code push to new branch, do to WebUI of project and create 'Merge Request'.
Then click the 'merge' button. 

### Reference 
https://docs.gitlab.com/ee/user/project/merge_requests/creating_merge_requests.html

https://docs.gitlab.com/ee/user/project/merge_requests/
