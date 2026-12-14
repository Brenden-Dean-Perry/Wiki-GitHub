# Wiki-GitHub
A wiki on GitHub.

## Common Commands
The most common Git commands are used for setting up projects, saving work, and collaborating with others.

### 🛠️ Project Setup
- git init: Start a new repository in your current folder.
- git clone <url>: Copy an existing project from a remote server (like GitHub) to your computer.
- git config --global user.name "Name": Set your name for commit history.
- git config --global user.email "email@example.com": Set your email for commit history.

### 📝 Daily Workflow
- git status: See which files are modified, staged, or untracked.
- git add <file>: Stage a specific file for your next commit.
- git add .: Stage all changed files in the current directory.
- git commit -m "message": Save your staged changes as a snapshot in history.
- git log: View a list of previous commits in chronological order.

### 🌿 Branching & Merging
- git branch: List all local branches; the current one is marked with an asterisk.
- git checkout -b <name>: Create a new branch and switch to it immediately.
- git switch <name>: Move from your current branch to a different one. (Modern alternative to git checkout.
- git merge <name>: Join the history of another branch into your current one.

#### ☁️ Remote Synchronization
- git pull: Fetch updates from the remote server and merge them into your local branch.
- git push: Upload your local commits to the remote repository.
- git fetch: Download changes from remote but do not merge them yet.

### 🔄 Undoing & Stashing
- git stash: Temporarily hide your uncommitted changes to get a clean directory.
- git stash pop: Bring back the most recently stashed changes.
- git reset <file>: Unstage a file while keeping your changes in the directory.
- git revert <sha>: Create a new commit that "undoes" a previous one safely.

## Guide
![GitHub Publishing Nuget](