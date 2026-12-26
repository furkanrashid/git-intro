Git: Using .gitignore
1. What is .gitignore?
Definition: .gitignore is a special configuration file in Git that tells Git which files and directories should be ignored and not tracked by the repository.

It is mainly used to prevent unnecessary files, temporary files, sensitive configuration files, and generated files from being uploaded to GitHub.

Examples of files to ignore:
- Temporary files.
- Log files.
- Password and configuration files.
- Compiled files.
- IDE settings.
- Dependency folders.
2. Steps to Use .gitignore
Step 1: Create a Git Repository
Create a new project folder and initialize Git.
git init


Step 2: Create a .gitignore File
Inside your project directory, create a file named:
.gitignore


Make sure there is no additional file extension such as .txt.
Step 3: Add Files and Folders to Ignore
Open the .gitignore file and write the names of files or folders you want Git to ignore.

Example:
# Ignore log files
*.log

# Ignore temporary files
*.tmp

# Ignore dependency folders
node_modules/

# Ignore environment files
.env

# Ignore build folders
build/

# Ignore IDE settings
.vscode/


Step 4: Check Git Status
Run the following command:
git status


Git will display the untracked files but will not list files that match your .gitignore rules.
Step 5: Add Files to Staging Area
git add .


Git will stage the files that are not ignored.
Step 6: Commit Changes
git commit -m "Added gitignore file"


Step 7: Push to GitHub
If your remote repository is already configured:
git push origin main


Your .gitignore file will also be uploaded to GitHub so that the same ignore rules apply to other developers working with the repository.


![alt text](image-9.png)
![alt text](image-10.png)