# Terminology

Basically, everything in git centers around (a) commits, (b) branches, and (c) local/remote locations where the code is stored. Most of the terms you encounter are just labels for one of those things-- a commit, a branch, or a location. Really, everything centers around commits, and labels for branches and locations are still just labels for particular commits.

* To see a log of commits, type `git log` (or maybe `git log --oneline`)
* To see all the branches, type `git branch` (or maybe `git branch -vv`)
* To see the remote locations where the code is, type `git remote` (or maybe `git remote -v`)

> Note: A "commit" is a complete snapshot of the entire codebase at a particular point in time. It has a unique hash, which is based on all the code in all your current files, as well as the hash of the previous commit. Git can always "recreate" a given commit, by replaying a series of changes between that commit and your current code.

Some terms:

|term     |Category  | Description                                                                            |
|---------|----------|----------------------------------------------------------------------------------------|
|HEAD     |Commit    | The commit that you are currently looking at (your files match this commit)            |
|master   |Branch    | Simply the default name for the first/primary branch. (You can add lots of branches and name them whatever you like)|
|origin   |Location  | Simply the default name for the first/primary remote server, usually GitHub. (You can add lots of remote servers, and name them whatever you like) |

Thus,

* `git reset --hard origin/master` resets your local files to look like the ones on the origin's copy of the master branch.
* `git reset --hard HEAD` resets your local files to look they do in your local commit that HEAD is pointing to (discarding any changes you've made without committing).

# Use `git log` to see what's going on

`git log` shows a record of commits. You can add flags to make this a very insightful look at the various branches people are working on.

* `--oneline` compresses commit logs to oneline
* `--graph` visually shows various branches being created then merged back
* `--all` shows all commits, even on branches that don't interact with yours
* `--date=relative` makes the dates human-friendly (ie, "one week ago" and "just now")

So: `git log --oneline --graph --all --date=relative` will show something like this:

![git_log_screenshot](https://user-images.githubusercontent.com/16504363/32153624-bce46fea-bcf9-11e7-9215-39a07c8cec27.png)

Here, you can see:

* Each line represents a commit
* The alphanumeric string in yellow is a shortened version of the hash that uniquely identifies that commit.
* Commit `65bb805` is labeled as `origin/master`, because `origin`'s (aka GitHub's) version of the `master` branch  is pointing there. It is also labeled as `HEAD` because my own current, local 'view' of the code matches this commit. It is also labeled as `origin/HEAD` because GitHub's current view of the code (the one that shows up on the homepage of this project) matches this commit.
* If you look at the commit labeled `origin/db_structure` you can follow that green line down to see that Carolyn probably created this branch off of the commit titled `fb13447` (commit message: "FAIL"). Before she could push, she pulled the more recent of version of the code (follow the red branch back to `65bb805`, where my `dusty-refactor` was merged.)