### These are the commands I use on a daily basis:

* `git status` - Tells me what files I've modified or added.
* `git log` - Shows the commit history of the branch I'm on, as well as where my current branch is relative to other branches, both local and remote.
* `git diff` - Shows line-by-line changes I've made to any files; it can be helpful to review what I've done thus far.
* `git checkout path/to/file` or `git checkout .` - This will reset file(s) to effectively undo your changes. The period version checks out eveything.
* `git checkout -b new-branch-name` - Creates a new local branch called "new-branch-name" based off of whatever branch I was previously on.
* `git checkout existing-branch-name` - Switches to an existing branch. Any existing changes will either persist, or cause the checkout to abort due to conflicts.
* `git fetch` or `git fetch remote-branch-name` - Fetches either all remote branches or the one specified, so you have it in your local history. You will still be on the branch you were on before, it doesn't check out anything.
* `git pull origin branch-name` - This will update the current branch you are on to the latest code that was on Github. You want to be on the branch that you are pulling. For example if you're on main and you run `git pull origin main` you are going to update your local main branch to the latest that is on Github's main branch.
* `git add path/to/file` or `git add -A` - Stages either specific files or all files so you can commit them. When you do `git status` you will notice the files are now staged.
* `git commit` or `git commit -m "your commit message"` - This does a commit to the branch you are on, effectively saving your work. Do not commit directly to the main branch; instead create your own feature branch first. Passing the `-m` flag lets you do an inline commit message, otherwise it will open a text editor so you can write your message.
* `git stash` - Stores all of your changes locally and gives you a clean working slate. This can be useful if you need to switch to another branch or pull, and you're not in a good spot to commit your work.
* `git stash apply` - Reapplies all changes that were saved the last time you did `git stash`.
* `git push origin your-branch-name` - Pushes your local branch to Github.
* `git merge branch-name` - Merges the branch specified into the branch you currently have checked out. This is useful if your local feature branch is not up-to-date with what's in main. Occasionally conflicts will occur and you will have to resolve and stage them, then do a merge commit.
* `git branch -l` - Shows all of my local branches
* `git branch -D branch-name` - Deletes a local branch. Note that this does not delete the branch in Github.