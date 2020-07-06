git pull origin master -> to get GitHub repo data to local repository.  
git reset --hard origin/baseline -> to overwrite local changes.  
Git push -u origin branch_name -> to push local repository changes to remote repository.  

git checkout . -> to discard any changes that's done  
git branch -d localBranchName -> delete branch locally  
git branch -m old_branch_name new_branch_name -> renaming branch locally
git push origin --delete remoteBranchName -> delete branch remotely  

Git branch ‘branch name’ -> creates new branch.  
Git checkout ‘branch name’ -> git switches to ‘branch name’, any changes done are applicable only to this branch.  

Git add . -> to add file to local repository.  
Git commit - m “your messagings ” -> to commit the changes to version control (in local repository).  
Git status -> to get the status of git.  
git rm -r --cached -> remove a file from git tracking. 

Git init -> to add a folder to git local repository.  
Git log -> to see all the commits done for the local repository. 

git pull origin master --allow-unrelated-histories -> to get GitHub repo data to local repository.  
git remote add origin “GutHub Repo url” -> adding GitHub repo to local repository.  
Git merge ‘branch name’ -> first you should already be in a branch (destination branch) where you want to take this merge. Changes in ‘branch name’ you have provided will be merged with the branch you are in currently.  
Git rebase ‘branch name’ -> first you should already be in a branch (destination branch) where you want to take this rebase. If there are new files/modification in ‘branch name’ branch, those will be pulled in to the branch you are currently in. If there are no new files/modification, it just says branch is ‘up to date’.  
Rebase -> pull changes from other branch and commit.
