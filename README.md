# Git Flow Cheat Sheet
---

- This document contains commonly used Git and Git Flow commands, along with when to use them and what they do.

## PART 1: Core Git Commands
---

### Repository Setup

| Command | When to Use | Function |
|----------|------------|----------|
| `git init` | Start a new project | Initializes a new Git repository |
| `git clone <repo_url>` | Copy existing project | Downloads repository to local machine |
| `git remote add origin <url>` | Connect local repo to GitHub | Adds remote repository |

### Checking Status & History

| Command | When to Use | Function |
|----------|------------|----------|
| `git status` | Before commit | Shows modified, staged, and untracked files |
| `git log` | View commit history | Shows commit details |
| `git log --oneline` | Quick history view | Shows compact commit history |
| `git diff` | Before staging | Shows file changes not yet staged |
| `git diff --staged` | Before commit | Shows staged changes |

### Staging & Committing

| Command | When to Use | Function |
|----------|------------|----------|
| `git add <file>` | Add specific file | Stages file for commit |
| `git add .` | Add all changes | Stages all modified files |
| `git commit -m "message"` | Save changes | Creates snapshot of staged files |
| `git commit --amend` | Modify last commit | Edits last commit message or adds changes |

### Branching

| Command | When to Use | Function |
|----------|------------|----------|
| `git branch` | List branches | Shows all branches |
| `git branch <name>` | Create branch | Creates new branch |
| `git checkout <branch>` | Switch branch | Moves to selected branch |
| `git checkout -b <name>` | Create & switch | Creates and switches branch |
| `git switch <branch>` | Modern alternative | Switch branch (new syntax) |
| `git merge <branch>` | Combine branches | Merges branch into current branch |
| `git branch -d <name>` | Delete branch | Deletes local branch |

### Pushing & Pulling

| Command | When to Use | Function |
|----------|------------|----------|
| `git push` | Upload commits | Push local commits to remote |
| `git push -u origin <branch>` | First push | Sets upstream branch |
| `git pull` | Update local branch | Fetch + merge from remote |
| `git fetch` | Check updates | Downloads remote changes without merging |

### Undo & Reset

| Command | When to Use | Function |
|----------|------------|----------|
| `git restore <file>` | Discard changes | Reverts file to last commit |
| `git reset --soft HEAD~1` | Undo commit (keep changes) | Moves HEAD back but keeps staged files |
| `git reset --hard HEAD~1` | Remove commit completely | Deletes commit and changes |
| `git stash` | Temporary save | Saves uncommitted changes |
| `git stash pop` | Restore stash | Applies stashed changes |

### Tag Commands

- Used for marking specific points in history, typically releases.

| Command | When to Use | Function |
|----------|------------|----------|
| `git tag` | List tags | Shows all tags |
| `git tag <tag_name>` | Create lightweight tag | Marks specific commit |
| `git tag -a v1.0.0 -m "Release 1.0.0"` | Create annotated tag | Adds version with message |
| `git show <tag_name>` | View tag details | Shows commit information |
| `git push origin <tag_name>` | Push specific tag | Uploads tag to remote |
| `git push origin --tags` | Push all tags | Uploads all local tags |


## PART 2: Git Flow Commands
---
- Git Flow is a branching model with structured workflow.

### Initialize Git Flow

| Command | When to Use | Function |
|----------|------------|----------|
| `git flow init` | Setup Git Flow | Initializes Git Flow in project |

It creates:
- main
- develop

### Feature Branch

- Used for new features.

| Command | When to Use | Function |
|----------|------------|----------|
| `git flow feature start <name>` | Start new feature | Creates feature branch from develop |
| `git flow feature finish <name>` | Complete feature | Merges feature into develop |
| `git flow feature publish <name>` | Push feature branch | Uploads feature branch to remote |
| `git flow feature pull origin <name>` | Get remote feature | Pulls feature branch |

### Release Branch

- Used before production deployment.

| Command | When to Use | Function |
|----------|------------|----------|
| `git flow release start <version>` | Prepare release | Creates release branch from develop |
| `git flow release finish <version>` | Deploy release | Merges into main & develop + tags version |
| `git flow release publish <version>` | Push release | Upload release branch |

### Hotfix Branch

- Used for urgent production bugs.

| Command | When to Use | Function |
|----------|------------|----------|
| `git flow hotfix start <version>` | Fix production bug | Creates hotfix from main |
| `git flow hotfix finish <version>` | Complete hotfix | Merges into main & develop |
| `git flow hotfix publish <version>` | Push hotfix | Upload hotfix branch |


## PART 3: Typical Git Flow Workflow
---

### Feature Development

1. `git flow feature start login-api`  
2. Work and commit  
3. `git flow feature finish login-api`  
4. Push develop branch  

### Release Deployment

1. `git flow release start 1.0.0`  
2. Final fixes  
3. `git flow release finish 1.0.0`  
4. `git push origin main --tags`  

### Emergency Fix

1. `git flow hotfix start 1.0.1`  
2. Fix bug  
3. `git flow hotfix finish 1.0.1`  
4. Push changes  


## Semantic Versioning (SemVer)
---

- Git Flow commonly follows Semantic Versioning format:

```
MAJOR.MINOR.PATCH
```

### Version Meaning

- **MAJOR** → Breaking changes  
- **MINOR** → New features (backward compatible)  
- **PATCH** → Bug fixes  

### Examples

- `1.0.0` → Initial stable release  
- `1.0.1` → Bug fix  
- `1.1.0` → New feature added  
- `2.0.0` → Breaking change introduced  

## Branch Structure Overview
---

main → Production-ready code  
develop → Integration branch  
feature/* → New features  
release/* → Pre-production  
hotfix/* → Emergency fixes  

## Useful Best Practices
---

- Commit small and meaningful changes  
- Use clear commit messages  
- Pull before pushing  
- Delete merged branches  
- Never commit directly to main in Git Flow  
- Tag every production release  

## Summary
---

Git = Version control system  
Git Flow = Structured branching strategy  

Git manages history.  
Git Flow manages workflow.  
