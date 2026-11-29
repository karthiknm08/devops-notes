# Git and GitHub – Assignment Questions

### 1. What is the difference between Git and GitHub?

Git is a distributed version control system used to track changes in source code. GitHub is a cloud-based platform used to host Git repositories and collaborate with other developers.

### 2. What is a remote repository, and why do we need one?

A remote repository is a Git repository hosted on a server or platform such as GitHub. It allows developers to share code, collaborate, maintain backups and access projects from different computers.

### 3. What is the difference between git clone and git init?

- `git clone`: Downloads an existing remote repository to the local computer.
- `git init`: Creates a new empty Git repository in the current directory.

### 4. What is the difference between git commit and git push?

- `git commit`: Saves staged changes in the local repository.
- `git push`: Uploads local commits to the remote repository.

### 5. What is the difference between git diff, git diff --staged and git diff HEAD?

- `git diff`: Shows changes that are not staged.
- `git diff --staged`: Shows changes that are staged but not committed.
- `git diff HEAD`: Shows all changes compared with the latest commit, including staged and unstaged changes.

### 6. What is the difference between git restore <file> and git restore --staged <file>?

- `git restore <file>`: Discards unstaged changes in the working directory.
- `git restore --staged <file>`: Removes changes from the staging area but keeps the modifications in the working directory.

### 7. What is the difference between git reset --soft, --mixed and --hard? Which one is dangerous, and why?

- `git reset --soft HEAD~1`: Removes the latest commit from the current branch history but keeps changes staged.
- `git reset --mixed HEAD~1`: Removes the latest commit and keeps changes unstaged in the working directory.
- `git reset --hard HEAD~1`: Removes the latest commit and discards changes from the working directory and staging area.

Hard reset is dangerous because it can permanently discard uncommitted changes and make commits unreachable from the current branch.

### 8. Why should you commit often and write clear commit messages?

Frequent commits help track changes and make it easier to identify and fix errors. Clear commit messages explain what was changed and make project history easier to understand.
