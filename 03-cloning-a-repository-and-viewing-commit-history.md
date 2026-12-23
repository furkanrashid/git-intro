Git Clone – Definition and How to Clone a Repository
1. What is Git Clone?
Git Clone is a Git command used to copy an existing remote repository from platforms like GitHub or GitLab to your local computer.

It downloads the project's files, folders, commit history, branches and other repository information.

In simple words, Git Clone allows a developer to download an existing project and work on it locally.

Syntax:
git clone <repository-url>


2. How to Clone a Repository
Follow these steps to clone a repository from GitHub.
Step 1: Open GitHub
- Visit GitHub.
- Find the repository you want to download.
- Open that repository.
Step 2: Copy the Repository URL
- Click the green Code button.
- Select HTTPS.
- Copy the repository URL.
Example:
https://github.com/user/project.git


Step 3: Open Git Bash or Terminal
Open Git Bash or the command prompt on your computer.

Navigate to the folder where you want to save the project.

Example:
cd Desktop


Step 4: Execute Git Clone Command
Enter the following command:
git clone https://github.com/user/project.git


Git will download the repository to your computer.
Step 5: Open the Cloned Repository
Move inside the downloaded project folder:
cd project


Step 6: Verify the Repository
Use the following command:
git status


It displays the current status of your local repository.



git clone URL	            Clones a repository.
git clone URL folder-name	Clones a repository into a specified folder.
git clone --depth 1 URL	    Clones only the latest commit history.
git remote -v	            Displays remote repository URLs.
git status	                Checks the current repository status.




2. Git Log Command
Definition:

The git log command is used to display the commit history of a Git repository.

It shows information about previous commits, including commit ID, author name, date, and commit message.

Syntax:
git log


Working of Git Log:
1. Git reads the repository's commit history.
2. It displays the latest commit first.
3. It shows details of each commit.
4. Users can check previous changes and understand the development history.
Information Displayed by Git Log:
- Commit ID: Unique identification number of a commit.
- Author: Name of the person who made the commit.
- Date: Date and time of the commit.
- Commit Message: Description of changes made in the commit.
Important Git Log Options
Command	Description
git log	                Displays complete commit history.
git log --oneline	    Displays each commit in a single line.
git log -5          	Displays the latest 5 commits.
git log --graph     	Displays commit history in graphical form.
"git log --author=""Name"""	Displays commits made by a particular author.
git log --stat	            Displays commit history with file change statistics.
git log --oneline --graph	Displays a compact graphical commit history.

![alt text](<image copy.png>)!
[alt text](image.png)
