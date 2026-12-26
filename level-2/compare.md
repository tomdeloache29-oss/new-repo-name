# By hand, then the agent

## What I did by hand

I ran the commands myself in Git Bash: git init, add, commit, checkout -b and push. Then I opened and merged the pull request on GitHub. I asked Claude for help when I got stuck. My biggest problem was "nothing to commit" over and over, because I had two folders named level-1 and kept putting files in the wrong one.

## What the agent did

I told it what I wanted and it made notes.md, committed it, made the update-notes branch and changed the line. It wrote its own commit messages. It tried to open the pull request with gh, which I don't have installed, so it gave me a link and I opened and merged it myself. It was also in auto mode for at least part of this, so it could approve routine steps without asking me.

## One thing the agent could have done better, and what I changed

I ran git show HEAD after the first commit (3170012). The file was right, but the message had a "Co-Authored-By: Claude Opus 5.6" line I didn't ask for. I left that commit alone and told it not to add that again. Then I read the next commit (608f0e2) and the line was gone. Only notes.md changed:

```diff
-Cedar Ridge, 12 units, asking 1750000
+Cedar Ridge, 12 units, asking 1750000, cap rate pending
```

The commit message, "Note that Cedar Ridge cap rate is pending", matched the diff.

## What I would check first next time

What mode it's in, before I give it anything to do. Then the full commit message and the list of files it touched, not just the lines I asked for.
