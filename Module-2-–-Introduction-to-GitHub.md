# Module 2 – Introduction to GitHub

> **GH-900 GitHub Foundations**
>
> Learn the fundamentals of GitHub, understand the GitHub Flow workflow, explore collaboration capabilities, and become familiar with the GitHub platform and ecosystem.

---

## Module Overview

GitHub is the world's leading AI-powered developer platform that enables individuals and teams to build, collaborate, and deploy software. In this module, learners explore the core concepts of GitHub, how teams work together using GitHub Flow, and the platform features that support modern software development.

### Duration

Approximately 30–45 minutes

### Learning Objectives

After completing this module, you will be able to:

- Describe GitHub and its purpose.
- Explain the key components of GitHub Flow.
- Understand how GitHub supports collaboration.
- Identify common GitHub platform features and capabilities.
- Navigate core GitHub resources and repositories.
- Collaborate with others using issues, pull requests, and discussions.

---

# Module Contents

## Unit 1: Introduction

### Topics Covered

- What is GitHub?
- Why developers and organizations use GitHub
- The role of GitHub in the software development lifecycle
- How GitHub extends Git through collaboration and project management features

### Key Takeaway

GitHub builds on Git by providing a cloud-based platform where developers can store code, collaborate, review changes, automate workflows, and manage projects.

---

## Unit 2: What Is GitHub?

### Definition

GitHub is a cloud-based platform that uses Git for version control and provides tools that help teams collaborate throughout the software development lifecycle.

### Core Capabilities

#### Version Control

- Store source code safely
- Track changes over time
- Review project history
- Restore previous versions when needed

#### Collaboration

- Work with teams across locations
- Review and discuss code changes
- Contribute through pull requests
- Communicate using comments and discussions

#### Project Management

- Create and manage issues
- Track tasks and progress
- Organize work using GitHub Projects
- Manage milestones and releases

#### Security

- Code scanning
- Secret scanning
- Dependency alerts
- Security advisories

#### Automation

- GitHub Actions
- Continuous Integration (CI)
- Continuous Deployment (CD)
- Workflow automation

### Common GitHub Terms

| Term | Description |
|--------|-------------|
| Repository | A project containing files, folders, history, and configuration. |
| Commit | A saved snapshot of changes. |
| Branch | An independent line of development. |
| Pull Request | A request to merge changes into another branch. |
| Fork | A personal copy of another repository. |
| Issue | A work item, bug report, enhancement request, or discussion topic. |

---

## Unit 3: Components of GitHub Flow

### What Is GitHub Flow?

GitHub Flow is a lightweight workflow that allows teams to collaborate on software development while maintaining stability in the main branch.

---

### Step 1: Create a Branch

Create a new branch from `main` to isolate your work.

**Purpose:**

- Develop features independently
- Avoid impacting production code
- Enable safer collaboration

Example:

```bash
feature/login-page
bugfix/api-timeout
```

---

### Step 2: Make Changes

Work within your branch by:

- Adding code
- Updating documentation
- Fixing bugs
- Creating new features

Commit changes frequently with meaningful commit messages.

---

### Step 3: Open a Pull Request

A pull request (PR) initiates discussion about proposed changes.

Benefits include:

- Peer review
- Feedback collection
- Automated validation
- Transparency

Typical pull request contents:

- Description of changes
- Related issue links
- Reviewers
- Validation results

---

### Step 4: Review and Discussion

Team members can:

- Leave comments
- Suggest improvements
- Request modifications
- Approve changes

This process helps maintain code quality and knowledge sharing.

---

### Step 5: Merge Changes

Once approved:

- Changes are merged into the target branch
- Feature branch can be deleted
- Work becomes part of the project history

---

## GitHub Flow Diagram

```text
main
 │
 ├── Create Branch
 │
 ├── Make Changes
 │
 ├── Commit Changes
 │
 ├── Open Pull Request
 │
 ├── Review & Discuss
 │
 └── Merge into main
```

---

## Unit 4: GitHub Is a Collaborative Platform

GitHub is much more than source control. It provides tools that help teams communicate and coordinate work.

---

### Collaboration Features

#### Pull Requests

Used to:

- Propose changes
- Request reviews
- Discuss code
- Validate updates prior to merging

---

#### Issues

Track:

- Bugs
- Tasks
- Enhancements
- Documentation work
- Feature requests

Common Issue Elements:

- Labels
- Assignees
- Milestones
- Linked pull requests

---

#### Discussions

Provide a dedicated space for:

- Questions
- Announcements
- Ideas
- Community engagement

---

#### Notifications

GitHub keeps users informed through:

- Mentions
- Review requests
- Pull request updates
- Issue activity

---

#### Wikis

Repositories can include a wiki used to:

- Document solutions
- Share operational guides
- Publish project information
- Create knowledge bases

---

### Collaboration Benefits

- Improved transparency
- Centralized communication
- Faster reviews
- Better knowledge sharing
- Increased productivity

---

## Unit 5: GitHub Platform Management

Organizations use GitHub to manage users, permissions, repositories, and governance.

---

### GitHub Account Types

| Account Type | Description |
|--------------|-------------|
| Personal Account | Individual user account. |
| Organization | Shared ownership and team management. |
| Enterprise | Large-scale governance and administration. |

---

### Access Management

GitHub provides:

- Team-based permissions
- Repository access controls
- Authentication policies
- Security settings

---

### Enterprise Features

Organizations can implement:

- Centralized administration
- Security policies
- Compliance controls
- User management
- Audit capabilities

---

### Governance Considerations

Administrators should:

- Apply least-privilege access
- Monitor security alerts
- Review repository permissions
- Enforce organizational standards

---

## Unit 6: Exercise – Guided Tour of GitHub

### Exercise Goals

Learners explore the GitHub platform by:

- Navigating repositories
- Reviewing issues
- Exploring pull requests
- Viewing discussions
- Examining repository settings
- Understanding repository structure

### Skills Practiced

- Repository navigation
- Reading project documentation
- Understanding repository organization
- Locating collaboration features

---

## Module Assessment

### Knowledge Check Topics

Learners should be able to answer questions related to:

- GitHub fundamentals
- GitHub Flow
- Branching and pull requests
- Collaboration tools
- Repository management
- GitHub organizational structures

---

## Summary

In this module, you learned:

✅ What GitHub is and why organizations use it

✅ How GitHub extends Git with collaboration features

✅ The components of GitHub Flow

✅ How pull requests support code reviews

✅ How issues and discussions improve teamwork

✅ How organizations manage users, permissions, and repositories

✅ How GitHub supports modern software development practices

---

# Key Exam Objectives (GH-900)

This module supports the following GitHub Foundations skills:

- Understand Git and GitHub basics
- Describe GitHub platform capabilities
- Explain GitHub Flow
- Understand repository collaboration
- Recognize organizational and enterprise management concepts

---

# Additional Learning Resources

## Microsoft Learn

- GitHub Foundations Certification
- GitHub Foundations Learning Path
- GitHub Documentation
- GitHub Skills

## GitHub Documentation

- Repositories
- Pull Requests
- Issues
- Discussions
- GitHub Flow

---

# Next Module

➡ **Module 3 – Introduction to GitHub's Products**

Topics include:

- GitHub account types and plans
- GitHub Desktop
- GitHub Mobile
- GitHub billing concepts
- License usage reporting
- Metered usage reporting