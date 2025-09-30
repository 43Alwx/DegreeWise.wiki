# Git Workflow Guide - CodePath

A simple guide for pulling changes and committing your work.

---

## 📥 Pulling Changes (Getting Latest Code)

### Before You Start Working Each Day

Always pull the latest changes to avoid conflicts:

```bash
# Make sure you're on the main branch
git checkout main

# Pull the latest changes
git pull origin main
```

### If You're Working on a Feature Branch

```bash
# Switch to your feature branch
git checkout your-branch-name

# Pull latest changes from main into your branch
git pull origin main
```

---

## 💾 Committing Changes (Saving Your Work)

### Step 1: Check What Changed

```bash
# See which files you've modified
git status

# See the actual changes in your files
git diff
```

### Step 2: Stage Your Changes

**Add specific files:**
```bash
git add src/app/page.tsx
git add src/components/Header.tsx
```

**Or add all changed files:**
```bash
git add .
```

### Step 3: Commit Your Changes

```bash
git commit -m "Your commit message here"
```

**Good commit message examples:**
```bash
git commit -m "Add user authentication feature"
git commit -m "Fix navigation bar styling on mobile"
git commit -m "Update database schema for courses table"
```

### Step 4: Push to GitHub

```bash
# Push to main branch
git push origin main

# Or push to your feature branch
git push origin your-branch-name
```

---

## 🚀 Complete Workflow Example

### Scenario: You want to update the homepage

```bash
# 1. Pull latest changes
git pull origin main

# 2. Make your changes in VS Code
# Edit src/app/page.tsx

# 3. Check what changed
git status
git diff

# 4. Stage your changes
git add src/app/page.tsx

# 5. Commit with a message
git commit -m "Update homepage hero section styling"

# 6. Push to GitHub
git push origin main
```

---

## 🌿 Working with Branches (Recommended for Features)

### Create a New Branch

```bash
# Create and switch to a new branch
git checkout -b feature/transcript-upload

# Or do it in two steps
git branch feature/transcript-upload
git checkout feature/transcript-upload
```

### Work on Your Branch

```bash
# Make changes, then commit
git add .
git commit -m "Add transcript upload component"
git push origin feature/transcript-upload
```

### Merge Your Branch Back to Main

```bash
# Switch to main branch
git checkout main

# Pull latest changes
git pull origin main

# Merge your feature branch
git merge feature/transcript-upload

# Push to GitHub
git push origin main

# Delete the feature branch (optional)
git branch -d feature/transcript-upload
```

---

## 🔄 Common Daily Workflows

### Morning Routine (Start of Day)

```bash
git checkout main
git pull origin main
npm install  # In case dependencies changed
npm run dev  # Start working
```

### End of Day (Save Your Work)

```bash
git add .
git status  # Review what you're committing
git commit -m "Describe what you did today"
git push origin main
```

### Before Lunch/Break (Quick Save)

```bash
git add .
git commit -m "WIP: Working on feature X"  # WIP = Work In Progress
git push origin main
```

---

## ⚠️ Handling Merge Conflicts

If you see a merge conflict:

### Step 1: Pull and See the Conflict

```bash
git pull origin main
# You'll see: CONFLICT (content): Merge conflict in src/app/page.tsx
```

### Step 2: Open the Conflicting File

Look for conflict markers:
```tsx
<<<<<<< HEAD
Your changes
=======
Their changes (from GitHub)
>>>>>>> main
```

### Step 3: Resolve the Conflict

Edit the file to keep what you want:
```tsx
// Remove the markers and keep the correct code
The final code you want to keep
```

### Step 4: Mark as Resolved

```bash
git add src/app/page.tsx
git commit -m "Resolve merge conflict in page.tsx"
git push origin main
```

---

## 🛠️ Useful Git Commands

### View History

```bash
# See commit history
git log

# See commit history (one line per commit)
git log --oneline

# See recent commits with changes
git log -p -2
```

### Undo Changes

```bash
# Undo changes to a file (before staging)
git checkout -- src/app/page.tsx

# Unstage a file (but keep changes)
git reset HEAD src/app/page.tsx

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes) ⚠️ DANGEROUS
git reset --hard HEAD~1
```

### Check Status

```bash
# See what branch you're on and what's changed
git status

# See remote repository info
git remote -v

# See all branches
git branch -a
```

---

## 📋 Commit Message Best Practices

### Good Commit Messages ✅

```bash
git commit -m "Add login form validation"
git commit -m "Fix typo in README"
git commit -m "Update API endpoint for course data"
git commit -m "Refactor authentication logic"
git commit -m "Add tests for transcript parser"
```

### Bad Commit Messages ❌

```bash
git commit -m "fixed stuff"
git commit -m "asdf"
git commit -m "updated files"
git commit -m "changes"
git commit -m "idk"
```

### Commit Message Format

```
<type>: <short description>

Examples:
feat: Add user profile page
fix: Resolve login button not working
docs: Update setup instructions
style: Format code with Prettier
refactor: Simplify course validation logic
test: Add unit tests for prerequisite checker
```

---

## 🤝 Collaborating with Your Partner

### Before You Start Working

```bash
# Always pull first!
git pull origin main
```

### Before You Push

```bash
# Make sure your code works
npm run lint
npm run build

# Then push
git push origin main
```

### Communication Tips

- 💬 Tell your partner before working on the same file
- 🔔 Let them know when you push major changes
- 📝 Write clear commit messages so they know what changed
- ✅ Pull frequently to avoid big conflicts

---

## 🆘 Emergency Commands

### "I messed up, start over!"

```bash
# Discard ALL local changes and match GitHub
git fetch origin
git reset --hard origin/main
```

### "I committed to the wrong branch!"

```bash
# Copy the commit message first!
# Then undo the commit
git reset --soft HEAD~1

# Switch to correct branch
git checkout correct-branch

# Commit again
git add .
git commit -m "Your message"
```

### "Help, I don't know what's happening!"

```bash
# Check what branch you're on
git status

# Check what's different from GitHub
git fetch origin
git diff origin/main

# When in doubt, ask your partner!
```

---

## 📚 Quick Reference

| Command | What It Does |
|---------|--------------|
| `git status` | Show what files changed |
| `git pull` | Get latest code from GitHub |
| `git add .` | Stage all changes |
| `git commit -m "msg"` | Save changes with message |
| `git push` | Upload changes to GitHub |
| `git log` | View commit history |
| `git diff` | See what changed in files |
| `git branch` | List all branches |
| `git checkout -b name` | Create new branch |

---

## 🎯 Team Workflow Summary

### Mac Developer

```bash
# Morning
git pull origin main
npm install
npm run dev

# Working
# ... make changes ...
git add .
git commit -m "Clear message"
git push origin main

# End of Day
git push origin main
```

### Windows Developer

```bash
# Same commands work on Windows!
# Morning
git pull origin main
npm install
npm run dev

# Working
# ... make changes ...
git add .
git commit -m "Clear message"
git push origin main

# End of Day
git push origin main
```

**Git commands are the same on Mac and Windows!** 🎉

---

## 💡 Pro Tips

1. **Commit often** - Small commits are easier to understand than huge ones
2. **Pull before you push** - Avoid conflicts by staying up to date
3. **Test before pushing** - Make sure `npm run dev` works
4. **Use branches for big features** - Keep main branch stable
5. **Write clear messages** - Your future self will thank you
6. **Communicate** - Talk to your partner about what you're working on

---

## 🔗 Additional Resources

- [GitHub Desktop](https://desktop.github.com/) - GUI alternative to command line
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [Learn Git Branching](https://learngitbranching.js.org/) - Interactive tutorial

---

**Questions?** Ask your teammate or create a GitHub Discussion!
