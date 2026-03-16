Git Alias for Commit History

To make it easier to view the commit history, I created a Git alias:

git config --global alias.history "log --oneline --graph --all"

With this alias, I can run:

git history
output:

* 20ef66c (HEAD -> recoverd-branch) mistake commit
* 2dd95d3 (master) stuff
* 99edfdf update

and see a clean and visual representation of all commits.
