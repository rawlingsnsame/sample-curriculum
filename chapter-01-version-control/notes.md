# Version Control with Git

Git records the history of a project as a series of commits. A commit is a snapshot
of the tracked files at a point in time, together with a short message that explains
what changed and why. Good commit messages describe the intent of the change in one
line, so a reader can follow the history without opening every diff.

Day to day work follows a simple rhythm. You edit files, stage the changes you want
to record, and commit them with a message. Staging lets you group related edits into
one meaningful commit rather than dumping everything at once.

Branches let you work on a feature without disturbing the main line of development.
You create a branch, make your commits there, and later merge it back. When two
branches change the same lines, git reports a conflict that you resolve by hand
before the merge completes.

A pull request is how a branch is proposed for review before it joins the main
branch. It gives a teammate a chance to read the change, comment, and approve it.
Working this way keeps the main branch stable and makes each contribution visible.
