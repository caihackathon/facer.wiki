1. `git branch <new_branch_name> <from_branch>` to create a new branch locally
1. Alternatively, you can omit the last parameter if you are branching from the currently checked out branch
1. Modify and commit changes to new branch as needed.
1. `git push -u origin <new_branch_name>`to push new branch to Github
1. Go to GitHub and verify you can see your new branch
1. After more committed changes, push changes to GitHub: `git push origin <new_branch_name>`
1. To be able to use the abbreviated command: `git push`
  * `git config --global push.default simple`  this is a one time config step for your entire local repo
  * `git checkout <new_branch_name>`  to make your new_branch the currently checked out branch
8. Now if you run `git push` it will push the currently checked out branch to same branch name on GitHub 