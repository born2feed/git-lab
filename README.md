GIT LAB – PROGRAMS 1 TO 12
Algorithms + Step-wise Command Summary
Quick revision notes based on the uploaded Git lab manual. Replace sample paths, URLs, branch names, and commit IDs with the values used in your practical.
PROGRAM 1 – Setting Up and Basic Commands
Algorithm
1. Open Git Bash and move to the required directory.
2. Initialize a new Git repository.
3. Create a new file and add content to it.
4. Check the repository status.
5. Add the file to the staging area.
6. Commit the changes with a suitable message.
Commands / Steps
Initialize the repository
git init
Create a file
touch hello.txt
Add content to the file
echo "This is my first Git file." > hello.txt
Check repository status
git status
Stage the file
git add hello.txt
Commit the changes
git commit -m "Initial commit: Added hello.txt"

PROGRAM 2 – Creating and Managing Branches
Algorithm
1. Open Git Bash and navigate to the project directory.
2. Create a new branch named feature-branch.
3. Switch to feature-branch and make changes.
4. Stage and commit the changes.
5. Switch back to master.
6. Merge feature-branch into master.
7. Optionally delete the feature branch after merging.
Commands / Steps
Open the project directory
cd /path/to/your/project
Create a feature branch
git branch feature-branch
Switch to the feature branch
git checkout feature-branch
Make changes and commit
echo "This is content from feature-branch" >> hello.txt
git add hello.txt
git commit -m "Updated hello.txt in feature-branch"
Switch to master
git checkout master
Merge the feature branch
git merge feature-branch
Delete the branch (optional)
git branch -d feature-branch

PROGRAM 3 – Stashing Changes
Algorithm
1. Open Git Bash and navigate to the project directory.
2. Modify an existing file.
3. Stash the uncommitted changes to temporarily save them.
4. Switch to another branch.
5. Apply the stashed changes in the new branch.
6. Optionally use stash pop to apply and remove the stash entry.
Commands / Steps
Open the project directory
cd /path/to/your/project
Make temporary changes
echo "Temporary changes before switching branch" >> hello.txt
Stash the changes
git stash
Switch to another branch
git checkout feature-branch
Apply the stashed changes
git stash apply
Apply and remove the stash (alternative)
git stash pop

PROGRAM 4 – Cloning a Remote Repository
Algorithm
1. Create a GitHub account/repository and copy its HTTPS URL.
2. Open Git Bash and navigate to the desired local folder.
3. Clone the remote repository.
4. Enter the cloned folder and verify its files.
5. Pull the latest remote changes.
6. Alternatively, fetch changes and merge the remote main branch.
Commands / Steps
Create a remote repository
Create a repository on GitHub and copy its HTTPS URL.
Open the local destination directory
cd /path/to/your/local/folder
Clone the remote repository
git clone https://github.com/username/git-prog4.git
Enter the cloned directory and list files
cd git-prog4
ls
Pull the latest changes
git pull
Fetch and merge manually (alternative)
git fetch origin
git merge origin/main

PROGRAM 5 – Fetching and Rebasing
Algorithm
1. Check the current branch.
2. Fetch the latest changes from the remote repository.
3. Switch to the feature branch if you are not already on it.
4. Rebase the feature branch onto origin/main.
5. Resolve any conflicts if required.
6. Force-push the rebased feature branch to the remote repository.
Commands / Steps
Check the current branch
git branch
Fetch remote changes
git fetch origin
Switch to the feature branch
git checkout feature-xyz
Rebase onto the updated main branch
git rebase origin/main
Push the rebased branch
git push origin feature-xyz --force

PROGRAM 6 – Merge with a Custom Commit Message
Algorithm
1. Initialize a new project directory.
2. Create a file, add it, and make the first commit on master.
3. Create and switch to feature-branch1.
4. Modify the file, stage the changes, and commit them.
5. Switch back to master.
6. Merge feature-branch1 into master using a custom merge commit message.
7. Add the remote repository and push master.
8. Optionally delete the feature branch.
Commands / Steps
Initialize a project directory
git init my-project
cd my-project
Create and commit the master version
echo "Master version" > welcome.txt
git add welcome.txt
git commit -m "master commit"
Create and switch to a feature branch
git checkout -b feature-branch1
Make changes and commit them
echo "Added login feature" >> welcome.txt
git add welcome.txt
git commit -m "branch commit"
Switch back to master
git checkout master
Merge with a custom message
git merge feature-branch1 --no-ff -m "Merge feature-branch1: implemented login functionality"
Add remote and push master
git remote add origin https://github.com/yourusername/my-project.git
git push origin master
Delete the feature branch (optional)
git branch -d feature-branch1

PROGRAM 7 – Git Tags and Releases
Algorithm
1. Initialize a Git repository.
2. Create a file, add content, stage it, and commit it.
3. Create a lightweight tag named v1.0.
4. List the tags and view the tagged commit.
5. If required, view commit history and tag an older commit.
6. Optionally add a remote and push the tag, or push all tags.
Commands / Steps
Initialize a repository
git init myproject
cd myproject
Create a file and commit it
echo "Version 1 of my project" > file.txt
git add file.txt
git commit -m "Initial commit"
Create a lightweight tag
git tag v1.0
List and inspect tags
git tag
git show v1.0
Find commit IDs (for tagging an older commit)
git log --oneline
Tag a specific older commit (optional)
git tag v1.0 <commit-hash>
Add remote and push a tag (optional)
git remote add origin https://github.com/yourname/git-tag-demo.git
git push origin v1.0
Push all tags (alternative)
git push origin --tags

PROGRAM 8 – Cherry-Picking a Range of Commits
Algorithm
1. Check the current branch.
2. Create files, stage them, and make commits on the source branch.
3. View the commit IDs in source-branch.
4. Switch to master.
5. Cherry-pick the required range of commits.
6. If conflicts occur, resolve them and continue the cherry-pick.
7. Use the abort command if you need to cancel the cherry-pick.
Commands / Steps
Check the current branch
git branch
Create files, stage, and commit changes
echo "Line 1" > doc1.txt
git add doc1.txt
git commit -m "Commit A"
echo "Line 2" > doc2.txt
git add doc2.txt
git commit -m "Commit B"
echo "Line 3" > doc3.txt
git add doc3.txt
git commit -m "Commit C"
View commits in the source branch
git log source-branch --oneline
Switch to master
git checkout master
Cherry-pick the required commit range
git cherry-pick <start-commit>^..<end-commit>
Continue after resolving conflicts
git cherry-pick --continue
Abort cherry-picking if required
git cherry-pick --abort

PROGRAM 9 – Viewing Details of a Specific Commit
Algorithm
1. Open Git Bash and navigate to the required repository.
2. Identify or copy the commit ID to inspect.
3. Run git show or git log with the commit ID.
4. Observe the author, date, commit message, and changes introduced.
5. Use the oneline log command for a short list of commits.
Commands / Steps
Open the repository directory
cd /path/to/your/project
View full details of a commit
git show <commit-ID>
View one commit using git log
git log -n 1 <commit-ID>
View a concise commit summary
git log -n 1 --pretty=format:"%h - %an, %ar : %s" <commit-ID>
View all commits / short commit list
git log
git log --oneline

PROGRAM 10 – Listing Commits by Author and Date
Algorithm
1. Open Git Bash and navigate to the required repository.
2. Use git log with the author filter.
3. Set the starting date using --since.
4. Set the ending date using --until.
5. Display the matching commits, optionally in one-line format.
Commands / Steps
Open the repository directory
cd /path/to/your/project
List matching commits
git log --author="JohnDoe" --since="2023-01-01" --until="2023-12-31"
Display matching commits in one-line format
git log --author="JohnDoe" --since="2023-01-01" --until="2023-12-31" --oneline

PROGRAM 11 – Displaying the Last Five Commits
Algorithm
1. Open Git Bash and navigate to the required repository.
2. Use git log with the -5 option to display the latest five commits.
3. Optionally use --oneline for a compact display.
Commands / Steps
Open the repository directory
cd /path/to/your/project
Display the last five commits
git log -5
Display the last five commits in one-line format
git log --oneline -5

PROGRAM 12 – Undoing a Commit with git revert
Algorithm
1. Open Git Bash.
2. Create a project directory and initialize a Git repository.
3. Create a file, add content, stage it, and commit it.
4. Display the commit history to obtain the required commit ID.
5. Run git revert with that commit ID to undo its changes safely.
6. Verify the new revert commit in the history.
Commands / Steps
Create and enter the project directory
mkdir git-history-demo
cd git-history-demo
Initialize the repository
git init
Create a file and add content
touch sample.txt
echo "Git history example" > sample.txt
Stage the file
git add sample.txt
Commit the file
git commit -m "Added sample.txt file"
Find the commit ID
git log --oneline
Revert the required commit
git revert abc123
Verify the revert
git log --oneline
