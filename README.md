# git-basic-operations
Step 1: Create directory and navigate
 mkdir myprojectcd myproject.
Step 2: Initialize Git repository
 git init
Step 3: Create a file
 echo "Hello Git" > file1.txt
Step 4: Check status
 git status
Step 5: Add file to staging area
 git add file1.txt
Step 6: Commit changes
 git commit -m "Initial commit"
Step 7: Create a new branch
 git branch feature-branch
Step 8: Switch to the new branch
 git checkout feature-branch# or: git switch  feature-branch
Step 9: Modify file
 echo "New feature added" >> file1.txt
Step 10: Stage and commit changes
 git add file1.txtgit commit -m "Added new     feature"
Step 11: Switch to main branch
 git checkout main
Step 12: Merge the feature branch
 git merge feature-branch
Step 13: Delete branch
 git branch -d feature-branch