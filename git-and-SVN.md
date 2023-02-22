## Save changes and check-out a new branch (git stash)
* `git stash` : all files except untracked and .gitignored ones
* `git stash --include-untracked` : includes untracked files
* `git stash --all` : untracked and .gitignored too
* `git stash –patch` : interactive mode; you go one by one and decide what to stash  

It's preferable to **add a stash description** that will help you remember the reason for stashing and the content therein, once you'll come back to it:  
` git stash <various flags> save <descr>`  

Now you can list your stashes:  
`git stash list`  

And check out a new branch.  One you'll come back to it:  
`git stash list`: take note of the heading identifier of the stash you want to restore.  
`git stash pop stash@{<id>}`
