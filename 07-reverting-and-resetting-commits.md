Git: Reverting and Resetting Commits
In Git, revert and reset are two commands used to undo previous commits. Both help developers correct mistakes, but they work differently.
1. Git Revert
Definition: Git revert is a command used to undo the changes introduced by a previous commit by creating a new commit.

It does not delete the previous commit from the Git history. Instead, it creates another commit that reverses the changes.

Syntax:
git revert <commit-id>


Example:
git log --oneline
git revert a1b2c3d


Here, Git creates a new commit that reverses the changes made by commit a1b2c3d.

Important points:
- Does not delete previous commits.
- Creates a new commit.
- Preserves the Git commit history.
- Safe to use in shared repositories.
- Useful when changes have already been pushed to GitHub.
2. Git Reset
Definition: Git reset is a command used to move the current branch pointer to an earlier commit. It can also modify the staging area and working directory depending on the reset option.

Syntax:
git reset <commit-id>


Git reset has three main types:
A. Soft Reset (--soft)
git reset --soft HEAD~1


- Removes the latest commit from the current branch history.
- Keeps changes in the staging area.
- Changes are not deleted.
- You can commit them again.
B. Mixed Reset (--mixed)
git reset --mixed HEAD~1


- Removes the latest commit from the current branch history.
- Keeps changes in the working directory.
- Removes changes from the staging area.
- This is the default reset option.
C. Hard Reset (--hard)
git reset --hard HEAD~1


- Removes the latest commit from the current branch history.
- Removes changes from the staging area.
- Discards tracked working-directory changes.
- Can cause permanent loss of uncommitted work.
Use with caution
 Hard reset can delete work that you have not backed up.
3. Difference Between Git Revert and Git Reset
Feature	Git Revert	Git Reset
Purpose	Undo a commit	Move branch to an earlier commit
Commit history	Preserves history	Rewrites branch history
Creates new commit	Yes	No
Deletes old commit from branch history	No	Yes
Safe for shared repositories	Generally yes	Risky
Main usage	Undo pushed commits	Undo local commits
4. Understanding HEAD~1
In Git, HEAD refers to the latest commit on the current branch.
- HEAD – Current commit.
- HEAD~1 – One commit before the current commit.
- HEAD~2 – Two commits before the current commit.
- HEAD~3 – Three commits before the current commit.
Example:
git reset --soft HEAD~2


This moves the current branch back by two commits while keeping the changes staged.
5. Practical Examples
Example 1: Undo the latest commit but keep changes staged
git reset --soft HEAD~1


Example 2: Undo the latest commit and unstage changes
git reset --mixed HEAD~1


Example 3: Completely discard the latest commit and tracked changes
git reset --hard HEAD~1


Example 4: Undo a specific commit safely
git revert a1b2c3d


Example 5: Check commit history
git log --oneline


![alt text](image-4.png)
revert

reset
![alt text](image-5.png)
![alt text](image-6.png)