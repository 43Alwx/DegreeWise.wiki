## 🌿 Working with Branches (Recommended for Features)

### Your Team's Branch Structure

Your repository currently has:
- **main** - The primary branch
- **Alex-feature-branch** - Alex's personal feature branch
- **Gigi-feature-branch** - Gigi's personal feature branch

### Create a New Branch

```bash
# Create and switch to a new branch
git checkout -b feature/transcript-upload

# Or do it in two steps
git branch feature/transcript-upload
git checkout feature/transcript-upload
```

### Work on Your Personal Feature Branch

```bash
# Switch to your feature branch
git checkout Gigi-feature-branch  # or Alex-feature-branch

# Make changes, then commit
git add .
git commit -m "Add transcript upload component"
git push origin Gigi-feature-branch
```

### Keep Your Branch Updated with Main

**Option 1: Using pull (quick and easy)**
```bash
# While on your feature branch
git pull origin main
```

**Option 2: Using fetch then merge (more control)**
```bash
# Download changes from main
git fetch origin

# Check what changed before merging
git log origin/main
git diff origin/main

# Merge when ready
git merge origin/main
```

**Why fetch first?**
- See what changed before merging
- Avoid surprise conflicts
- Review teammate's changes first

### Merge Your Branch Back to Main

```bash
# Switch to main branch
git checkout main

# Pull latest changes
git pull origin main

# Merge your feature branch
git merge Gigi-feature-branch  # or Alex-feature-branch

# Push to GitHub
git push origin main

# Optionally, update your feature branch to match main
git checkout Gigi-feature-branch
git merge main
git push origin Gigi-feature-branch
```