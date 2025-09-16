**Git commands:**

1. Clone git hub repo
> git clone 'repo-url'(By default It clones default branch either master or main branch)

To clone particular branch
>git clone -b feature <repo-url>


If its asks user name and password for clone then execute the below 2 commands 

>git config --global user.email "sai@gmail"

>git config --global user.name "name"

2. check status of staged, un-staged and un-tracked files.

> git status

Staged Files: The files which are added for commit.

Un-Staged Files: The files which are modified but not added for commit.

Un-tracked files: Newly created files.


the below 3-7 steps are in order wise to push the changes to the branch.

10. to initialize git repo (to add .git folder in local)

> git init

3. To save the partial code as temporary 

> git stash

4. To take latest code which others did code commits

> git pull

5. To add files to the staging area (stash)

> git add .

> git add <file-name>

6. To commit code in local

> git commit -m 'commit message'

7. To push the changes to the git branch

> git push

8. To remove file from repo

> gt rm

9. To add file

> touch Demo.java

10 To create branch from master

> git branch -M main

11. to move code from main to master 

> git remote add origin 'git url'

> git push -u origin master

12. to restore the from staging area

> git restore --staged . (OR) git restore --staged (file name)

13. To check history commits

> git log

