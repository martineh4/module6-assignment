# Guide to GitHub and VS Code

## Project Overview
This project serves as a guide on how to use **GitHub** and **VS Code** for version control and collaborative projects. 

## Introduction
GitHub is a platform with version conotrol used to manage code and VS Code is a code editor that can be used in conjunction with GitHub to aid in development.

## Repository Setup
1. Create a new repository on GitHub
2. Clone your repository to create a local version
3. Open the cloned folder in VS Code
4. Add any initial files and commit changes
5. Push to main branch to upload to GitHub

## Branching and Commits
Branches allow you to edit your code without affecting the main project.
- Create a new branch:
    - git checkout -b \<branch-name\>
- Make and save changes with a commit:
    - git add \<file\>
    - git commit -m "Description of your update"
- Push the branch to GitHub:
    - git push origin \<branch-name\>

## Pull Requests and Review
- Open a pull request (PR) in GitHub once your branch is ready
- Explain what you changed and why
- Make self-comments
- Carefully Review and merge into main branch

## Merge Conflicts
Merge conflicts occur when two branches edit the same piece of code in different ways. Git does not know which version to keep, so you must resolve it manually. 

Steps to resolve a merge conflict in GitHub include:
1. Open the pull request with a merge conflict
2. Click **Resolve conflicts** and edit the file
    - Choose which version to keep
    - Combine the changes into one version
3. Click **Mark as resolved**
4. Click **Commit merge**
5. Merge the pull request into the main branch as usual

## Conclusion
Using GitHub and VS Code together creates an efficient workflow for developers. 
Knowing how to properly setup repositories, use branches, submit pull requests,
and resolve merge conflicts is crucial for effective collaboration and well-structured code.

## Screencast Overview
https://www.loom.com/share/a87136cfa05b4541a1d34b2777561935