## Use `git log` to see what's going on

`git log` shows a record of commits. You can add flags to make this a very insightful look at the various branches people are working on.

`--oneline` compresses commit logs to oneline
`--graph` visually shows various branches being created then merged back
`--all` shows all commits, even on branches that don't interact with yours
`--date=relative` makes the dates human-friendly (ie, "one week ago" and "just now")

So: `git log --oneline --graph --all --date=relative` will show something like this: