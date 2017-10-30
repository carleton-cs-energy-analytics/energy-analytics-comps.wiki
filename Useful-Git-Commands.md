## Terms

Basically, everything in git centers around (a) commits, (b) branches, and (c) local/remote locations where the code is stored. Most of the terms you encounter are just labels for one of those things-- a commit, a branch, or a location.

* To see a log of commits, type `git log` (or maybe `git log --oneline`)
* To see all the branches, type `git branch` (or maybe `git branch -vv`)
* To see the remote locations where the code is, type `git remote` (or maybe `git remote -v`)

Some terms:

|term     |Category  | Description                                     |
|---------|----------|-------------------------------------------------|
|HEAD     |Commit    | The commit that you are currently looking at (your files match this commit)            |
|master   |Branch    | Simply the default name for the "primary" branch. (It could be called anything)        |
|origin   |Branch    | Simply the default name for the "primary" remote server. (It could be called anything  |

## Use `git log` to see what's going on

`git log` shows a record of commits. You can add flags to make this a very insightful look at the various branches people are working on.

* `--oneline` compresses commit logs to oneline
* `--graph` visually shows various branches being created then merged back
* `--all` shows all commits, even on branches that don't interact with yours
* `--date=relative` makes the dates human-friendly (ie, "one week ago" and "just now")

So: `git log --oneline --graph --all --date=relative` will show something like this:

![git_log_screenshot](https://user-images.githubusercontent.com/16504363/32152912-f2461db4-bcf4-11e7-998c-968adf9f0bb5.png)

Here, you can see
* Each line represents a commit
* The alphanumeric string in yellow is a shortened version of the hash that uniquely identifies that commit.
* Commit `65bb805` is labeled as `origin/master` (because that'