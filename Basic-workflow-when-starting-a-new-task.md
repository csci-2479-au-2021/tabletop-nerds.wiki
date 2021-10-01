### When you start a new task in a sprint, these are the basic things you will want to do in git/Github:

1. **Assign yourself to the Github issue.** This lets others know you intend to work on the task.
2. **Ask any questions about the issue as needed.** Preferably via a comment on the issue so others can see, and it stays organized. Another good place is in the Teams homework channel.
3. **Move the issue into the "in progress" column when you begin work.** This lets others know you're actively working on the issue.
4. **Get the latest code on the main branch from Github.** You want to have the latest code when you get started. `git checkout main && git pull origin main`
5. **Create a new branch off of main for you to do your work on.** This way you'll be ready for a pull request when you're done. `git checkout -b firstname/your-feature` e.g. `andrew/game-list`
6. **Commit your work when you get to a good stopping point.** Even if the feature is not done, it's good to save your work once in awhile.
```
# stage all files to commit including new ones
git add -A
git commit -m "your commit message here"
```
7. **Push your branch to Github when your work is complete.** `git push origin your-branch-name`
8. **Create a Pull Request into the main branch.** In the description, [use change keywords](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue) to link the PR to your issue.
9. **Assign another student as a reviewer, as well as Andrew for visibility.**
