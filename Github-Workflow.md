

Questions:
 - The branching/PR approach sounds lot like Gitflow, do we differ from this proposal in any ways: https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow

    it's just too long to understand..


### About git pull

- Always use `git pull --rebase` unless you got a good reason.

- If you can't remember, try `git config --global pull.rebase true`.

- You usually have to do `git stash`, `git pull --rebase`, `git stash pop` when you have local changes.


### Branches

### Commits

- Make a commit for each update, not a commit includes all the updates or tasks.

- Mention the issue number in all commits when possible so that progress is visible in github issues. For example: "Fix build process. #88"

- Be careful what you add to the git repo, don't just do `git add .`. Use `git diff (filename)` or GUI to inspect the changes to be committed(another approach is using `git add -u`).

- If you need big files think twice if the files should be but to Google Drive instead (for example large database dumps or map-assets). If it's more than 5MB think twice.


### About Github desktop

- It's great for 2 things

- Commit.

- Revert.

- For other things like pull or push or branching, I prefer command lines.


### When you work on something

- Fork the repo or the branch

- Push your commits

- Send a pull request

- Some exceptions to this:

    - Have to push single fix ASAP (but we should avoid this)

    - You are working alone on a small project.


### When you need to do some change after a pull request is sent

- Just push your commits and the pull request will be auto-updated


### When others have done work on other branches and you want to include the changes

- Rebase your fork:

- Pull the other branches.

- Rebase, for example including the changes from master, goto your branch and do `git rebase master`.

- In case there's conflicts, solve them (I usually use `git mergetool`) and `git rebase --continue`.

- Push to Github:

    - You'll need to force the push because the commits are replaced during the rebase process: `git push --force`.

    - Exception:We should not use this approach if you are not the only one working on that branch (sometimes needed)


### When one or some remote branches got deleted and you want to cleanup your local

- `git remote prune origin` (where the `origin` is the remote name)
