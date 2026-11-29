# Three Areas of Git

Git works with three main areas.

## 1. Working Directory
This is where we create, modify and delete files.

## 2. Staging Area
This is where we prepare changes before committing.

Command:
git add filename

## 3. Repository
This stores committed changes and project history.

Command:
git commit -m "message"

## Git Workflow

Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
Remote Repository (GitHub)