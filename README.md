# git-basic-operations

mkdir myproject
cd myproject

git init
echo "Hello Git" > file1.txt


git status


git add file1.txt


git commit -m "Initial commit"


git branch feature-branch


git checkout feature-branch


echo "New feature added" >> file1.txt


git add file1.txt
git commit -m "Added new feature"

git checkout main


git merge feature-branch


git branch -d feature-branch

OUTPUT:
Initialized empty Git repository in /myproject/.git/
Switched to branch 'feature-branch'
[feature-branch a1b2c3d] Added new feature
Switched to branch 'main'
Updating... Fast-forward
 file1.txt | 1 +
Deleted branch feature-branch.

file1.txt content:
Hello Git
New feature added
```