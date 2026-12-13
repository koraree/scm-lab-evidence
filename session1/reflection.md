# Session 1 Reflection

### Q1. Why is a commit history useful when maintaining software?
A commit history records every change made to a project, showing what changed and why. If a bug breaks the software later, developers can inspect past commits to find where the error started and restore a working version. In my `scm-lab-evidence` repo, separate commits like `"Add student name to README"` and `"Add Session 1 notes"` make each update easy to trace.

### Q2. Explain the difference between Git and GitHub using your two repositories as examples.
Git is the local version control tool on my computer that tracks file changes, branches, and commits offline. GitHub is an online hosting platform that stores Git repositories in the cloud and provides collaboration tools like pull requests. For example, I built `scm-lab-evidence` locally on my laptop using Git commands first, whereas I completed the *Introduction to GitHub* exercise directly in my browser on GitHub.

### Q3. What risk does working on a branch and using a pull request reduce?
Working on a separate branch instead of editing `main` directly prevents unfinished or broken code from affecting the stable version of the project. Opening a pull request creates a review step where changes can be checked before they are merged. This reduces the risk of introducing bugs into `main` or causing merge conflicts when multiple people work together.

### Q4. Which commands changed only your computer and which changed GitHub?
Commands like `git init`, `git add`, `git commit`, `git switch`, `git merge`, `git branch -d`, and `git restore` changed only the files and history stored locally on my computer. `git clone` and `git pull` also updated only my local folders by downloading changes from GitHub onto my laptop. Only `git push` modified GitHub by uploading my local commits to the online repository.

---

### Part 1: Concept Definitions

| Term | Definition |
| :--- | :--- |
| **Repository** | A project folder along with its full commit history. |
| **Working tree (working directory)** | The files you currently see and edit in your folder on your computer. |
| **Staging area (index)** | The list of file changes selected with `git add` for the next commit. |
| **Commit** | A saved snapshot of staged changes with a message, author, and date. |
| **Branch** | A movable pointer to a separate line of commits for parallel work. |
| **Merge** | Combining the changes from one branch into another. |
| **Remote** | A copy of the repository hosted on another server, such as `origin` on GitHub. |
| **Push / Pull / Clone** | Upload local commits to a remote / download and integrate remote commits / copy a remote repository to your computer for the first time. |