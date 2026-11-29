# Git Commands

| Command | Purpose |
|---|---|
| git init | Initialize a repository |
| git clone | Copy a remote repository |
| git status | Check repository status |
| git add | Stage changes |
| git commit | Save changes |
| git push | Upload commits |
| git pull | Download and integrate changes |
| git log | View commit history |
| git diff | Compare changes |

git config	Configures Git settings	git config --global user.name "Name"	Username configured
git init	Initializes a repository	git init	Empty Git repository created
git clone	Copies remote repository	git clone URL	Repository downloaded
git status	Shows working tree status	git status	Shows modified/untracked files
git add	Stages changes	git add file.txt	File staged
git commit	Saves staged changes	git commit -m "message"	New commit created
git log	Displays commit history	git log	Detailed history displayed
git diff	Shows unstaged changes	git diff	Unstaged differences displayed
git restore	Discards working changes	git restore file.txt	Changes discarded
git reset	Moves branch to an earlier commit	git reset --soft HEAD~1	Commit removed from current history
git remote -v	Displays remote URLs	git remote -v	Fetch and push URLs displayed
git push	Uploads commits to remote	git push origin main	Changes uploaded