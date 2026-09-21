# Module 1: Introduction to Git and GitHub

Welcome to **Module 1: Introduction to Git and GitHub**.

In this module, you will learn the foundations of version control, Git, GitHub, repositories, commits, and project history. These concepts provide the foundation for collaborating on software, documentation, and other file-based projects.

---

## Module Overview

Version control allows individuals and teams to track changes to files over time. It provides a history of updates, helps contributors work together, and makes it possible to recover earlier versions when necessary.

Git is a distributed version control system used to manage changes to files and projects. GitHub is a cloud-based platform that hosts Git repositories and provides collaboration, automation, project management, and security capabilities.

---

## Learning Objectives

After completing this module, you should be able to:

- Define version control and explain why it is important.
- Describe the difference between Git and GitHub.
- Explain the purpose of a distributed version control system.
- Identify the primary components of a GitHub repository.
- Describe how commits record changes to project files.
- Review the commit history of a repository.
- Recognize common Git and GitHub terminology.
- Explain how GitHub supports individual and team collaboration.

---

## Module Topics

1. #1-what-is-version-control
2. #2-git-fundamentals
3. #3-github-overview
4. #4-repositories
5. #5-commits-and-history
6. #6-common-git-and-github-terminology
7. #knowledge-check
8. #hands-on-activity
9. [Module summary](#module1. What Is Version Control?

Version control is a system for tracking changes to files over time.

A version control system maintains a history of changes made to a project. This history can help contributors understand:

- What was changed
- Who made the change
- When the change was made
- Why the change was made

Version control is commonly associated with software development, but it can also be used to manage:

- Documentation
- Configuration files
- Websites
- Data projects
- Infrastructure definitions
- Training materials
- Markdown files
- Automation scripts

## Why Use Version Control?

Version control provides several important benefits.

### Change tracking

Every recorded change becomes part of the project's history.

### Collaboration

Multiple contributors can work on the same project while maintaining a shared record of changes.

### Recovery

Earlier versions of files can be reviewed or restored when necessary.

### Accountability

The project history identifies the contributor associated with each recorded change.

### Experimentation

Contributors can create separate branches to test changes without immediately modifying the primary version of the project.

---

## Centralized and Distributed Version Control

Version control systems are commonly categorized as centralized or distributed.

### Centralized version control

A centralized version control system stores the primary project history on a central server.

Contributors connect to that server to retrieve files and submit changes.

### Distributed version control

A distributed version control system allows contributors to maintain a complete local copy of the repository and its history.

Git is a distributed version control system.

This means contributors can perform many version control operations locally, including:

- Reviewing project history
- Creating branches
- Recording commits
- Comparing changes
- Merging work

---

# 2. Git Fundamentals

Git is a distributed version control system that tracks changes to files.

Git can be used locally on a computer, independently of GitHub. It manages the history and structure of a repository.

## Common Git Operations

| Operation | Description |
|---|---|
| Initialize | Create a new Git repository. |
| Clone | Download a complete copy of an existing repository. |
| Add | Select changed files to include in the next commit. |
| Commit | Record a snapshot of selected changes. |
| Branch | Create an independent line of development. |
| Merge | Combine changes from one branch into another. |
| Pull | Retrieve and integrate changes from a remote repository. |
| Push | Send local commits to a remote repository. |
| Status | Review the current state of the working directory. |
| Log | Review the repository's commit history. |

## Common Git Workflow

A basic Git workflow includes the following steps:

1. Create or clone a repository.
2. Create or edit project files.
3. Review the changed files.
4. Select the changes to include.
5. Create a commit with a descriptive message.
6. Push the commit to a remote repository.
7. Collaborate through GitHub.

> [!NOTE]
> Git manages version control, while GitHub hosts Git repositories and adds collaboration features.

---

## Git Example

The following commands demonstrate a basic local Git workflow:

```bash
git status
git add README.md
git commit -m "Update repository documentation"
git push