1. If you already have a local branch that is _tracking/associated with_ the remote branch, skip to step 2
  * `git branch -a ` to list all branches, local and remote.  Identify the remote branch you want to change.
  * `git branch <local_branch_name> origin/<remote_branch_name>` to create a local branch that is tracking the remote branch.
  * `git branch`  will list all local branches -- you should see your new local branch
2. `git checkout <local_branch_name>`  to make the branch you want to change the currently checked out branch
1. Create new files and modify files as necessary
1. `git add .`  or `git add <actual_file_name>` to make the new and modified files _tracked_
1. `git commit -m "message describing the modifications"` to commit the changes to the local branch
1. At this point, your <local_branch_name> is committed. You could switch to a different branch and work on changes there -- without any confusion. But don't switch branches yet.
1. `git push` to push your <local_branch_name> committed changes to GitHub 