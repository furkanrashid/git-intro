Git: Resetting a Commit
1. Definition
Git Reset is a command used to undo previous commits by moving the current branch (HEAD) to an earlier commit.

It allows developers to remove commits from the current branch history while deciding whether to keep or discard the changes made in those commits.
2. Steps to Reset a Commit
Step 1: Check Commit History
Use the following command to view previous commits:
git log --oneline


Example output:
a1b2c3d  Added login page
b2c3d4e  Updated homepage
c3d4e5f  Initial commit


Step 2: Select the Commit
Identify the commit to which you want to return.

For example, to go back to the previous commit, use:
HEAD~1


To go back two commits:
HEAD~2


Step 3: Choose the Reset Type
Git provides three types of reset operations.

A. Soft Reset
git reset --soft HEAD~1


- Removes the latest commit from branch history.
- Keeps changes in the staging area.
- Does not delete your actual file changes.
B. Mixed Reset
git reset --mixed HEAD~1


- Removes the latest commit from branch history.
- Keeps changes in the working directory.
- Removes changes from the staging area.
- This is the default reset option.
C. Hard Reset
git reset --hard HEAD~1


- Removes the latest commit from branch history.
- Discards tracked changes introduced after the target commit.
- Resets the staging area and working directory.
- Can cause loss of uncommitted work.
Warning
 Hard reset can permanently discard changes. Check your work before executing it.
3. Resetting to a Specific Commit
Instead of using HEAD~1, you can use a specific commit ID.


![alt text](image-11.png)
