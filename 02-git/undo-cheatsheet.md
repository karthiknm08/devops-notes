# Git Undo Cheatsheet

## 1. Undo an unwanted file edit

Command:

git restore filename

Purpose:
Discards unstaged changes in a file.

## 2. Unstage a wrongly staged file

Command:

git restore --staged filename

Purpose:
Removes the file from staging but keeps its modifications.

## 3. Undo the latest commit

Soft Reset:

git reset --soft HEAD~1

Keeps changes staged.

Mixed Reset:

git reset HEAD~1

Keeps changes unstaged.

Hard Reset:

git reset --hard HEAD~1

Discards changes and removes the latest commit from current
branch history.

Warning:
Hard reset can permanently delete uncommitted work.