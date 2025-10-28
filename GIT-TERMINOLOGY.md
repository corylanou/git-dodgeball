# Git Terminology for Beginners

Understanding Git is easier when you relate it to things you already know! Here are the key terms explained with real-world examples.

## Core Concepts

### Repository (Repo)

**What it is:** A project folder that Git tracks. Contains all your files plus the complete history of changes.

**Real-world analogy:** Like a Google Doc with unlimited undo history. You can see every version ever saved, who changed what, and when.

**Example:** The `git-collaboration-exercise` folder is a repository.

---

### Clone

**What it is:** Making a complete copy of a repository onto your computer.

**Real-world analogy:** Downloading a copy of a shared Google Doc so you can work on it offline. You get the document AND all its revision history.

**Command:** `git clone <url>`

**Example:** When you clone this exercise repo, you get all the files and the complete history of changes.

---

### Fork

**What it is:** Making your own copy of someone else's repository on GitHub (not just on your computer).

**Real-world analogy:** Like clicking "Make a copy" on a Google Doc. You now have your own version that you can edit without affecting the original. The original owner can't edit your copy, and you can't edit theirs.

**How it's different from clone:**

- **Fork** = copy on GitHub (online)
- **Clone** = copy on your computer (offline)

**Example:** You fork your instructor's repository so you have your own version to experiment with.

---

### Origin

**What it is:** A nickname for your fork's URL on GitHub (where you push your changes).

**Real-world analogy:** Your personal Google Drive folder. When you save your work, it goes to YOUR storage, not someone else's.

**Example:** When you push changes, they go to `origin` which is YOUR forked repository.

---

### Upstream

**What it is:** A nickname for the original repository that you forked from.

**Real-world analogy:** The original Google Doc that you made a copy from. You can check it to see if the owner made any updates, and you can pull those updates into your copy.

**Example:** Your instructor's repository is the `upstream`. You fetch from upstream to get the latest merged changes.

---

### Commit

**What it is:** Saving a snapshot of your changes with a description of what you did.

**Real-world analogy:** Like saving a checkpoint in a video game. You can always go back to this exact point if you need to.

**Command:** `git commit -m "Add my custom dodgeball rule"`

**Example:** When you add your rule to the dodgeball file, you commit it with a message explaining what you changed.

---

### Push

**What it is:** Uploading your commits from your computer to GitHub.

**Real-world analogy:** Uploading your saved video game to the cloud so you can play it from another device, or so others can see your progress.

**Command:** `git push origin main`

**Example:** After committing your rule, you push it to your fork on GitHub so you can create a pull request.

---

### Pull

**What it is:** Downloading changes from GitHub to your computer and merging them with your work.

**Real-world analogy:** When you open a Google Doc and it says "Updates available" and you click to get the latest version - that's pulling.

**Command:** `git pull upstream main`

**Example:** After your instructor merges other PRs, you pull those changes to get everyone else's rules.

---

### Pull Request (PR)

**What it is:** Asking the owner of a repository to accept your changes into their project.

**Real-world analogy:** Like suggesting edits to someone else's Google Doc. You're saying "Hey, I made some changes to my copy. Want to add them to yours?" The owner can review, comment, and decide whether to accept.

**Example:** After pushing your dodgeball rule, you create a PR asking your instructor to add your rule to the main document.

---

### Merge

**What it is:** Combining changes from one version into another.

**Real-world analogy:** When you're working on a group presentation and someone says "Let's combine our slides," you merge everyone's work into one final presentation.

**Example:** When your instructor clicks "Merge Pull Request," they're adding your rule to the official rules document.

---

### Merge Conflict

**What it is:** When Git can't automatically combine changes because two people edited the same part of a file in different ways.

**Real-world analogy:** Imagine two people editing the same Google Doc at the same time:

- Person A changes line 6 to: "Wear red jerseys"
- Person B changes line 6 to: "Wear blue jerseys"

Google Docs would show both edits and let you choose. Git does the same thing but asks YOU to manually decide what to keep.

**Example:** When two students both try to add their rule as #6, Git says "I don't know which rule should be #6 - you decide!"

---

### Branch

**What it is:** An independent line of development. Like a parallel universe for your code.

**Real-world analogy:** Creating a draft version of your essay to try a different introduction. Your original essay is still there untouched, but you're experimenting on a copy. If you like the new intro, you merge it back. If not, you delete the draft.

**Common branch names:**

- `main` - the primary version (like your final draft)
- `feature-xyz` - working on something new
- `bugfix-abc` - fixing a problem

**Example:** By default, you work on the `main` branch in this exercise.

---

## Quick Reference Table

| Term | What You Do | Where It Happens | Example |
|------|-------------|------------------|---------|
| **Fork** | Copy the repo | GitHub | Click "Fork" button |
| **Clone** | Download the repo | Your computer | `git clone <url>` |
| **Commit** | Save changes | Your computer | `git commit -m "message"` |
| **Push** | Upload changes | GitHub (your fork) | `git push origin main` |
| **Pull** | Download changes | Your computer | `git pull upstream main` |
| **Pull Request** | Suggest changes | GitHub | Click "New pull request" |
| **Merge** | Combine changes | GitHub or computer | Instructor merges your PR |

## Visual Guide

```text
Original Repo (Instructor's)
         │
         │ FORK (on GitHub)
         ↓
Your Fork (on GitHub) ← ORIGIN
         │
         │ CLONE (to your computer)
         ↓
Your Computer
         │
         │ Make changes
         │ COMMIT (save)
         │
         │ PUSH (upload)
         ↓
Your Fork (on GitHub)
         │
         │ Create PULL REQUEST
         ↓
Original Repo (Instructor's) ← UPSTREAM
         │
         │ Instructor MERGES
         ↓
Changes now in original!
         │
         │ PULL from UPSTREAM
         │ (get latest changes)
         ↓
Your Fork (updated!)
```

## Common Commands Cheat Sheet

```bash
# First time setup
git clone <url>                    # Copy repo to your computer
git remote add upstream <url>      # Remember where the original is

# Regular workflow
git status                         # See what changed
git add <filename>                 # Stage changes
git commit -m "message"           # Save changes
git push origin main              # Upload to your fork

# Syncing with upstream
git fetch upstream                 # Check for new changes
git merge upstream/main           # Bring those changes into your work
git push origin main              # Update your fork

# If things go wrong
git status                        # Always check this first!
git log                           # See commit history
git diff                          # See what changed
```

## Remember

- **Origin** = YOUR fork (where YOU push)
- **Upstream** = ORIGINAL repo (where you pull updates from)
- **Fork** happens on GitHub
- **Clone** brings it to your computer
- **Commit** saves locally
- **Push** uploads to GitHub
- **Pull Request** asks for your changes to be merged

## Still Confused?

That's totally normal! Git has a lot of terms, and they all sound similar at first. Here's the simplest way to think about it:

1. **Fork** = Get your own copy on GitHub
2. **Clone** = Download that copy to your computer
3. **Change** = Edit the files
4. **Commit** = Save your changes
5. **Push** = Upload to GitHub
6. **Pull Request** = Ask the instructor to accept your changes

Everything else is just details to make this process work smoothly!

## Practice Exercise

To help memorize these terms, try explaining them to a friend or family member who doesn't code. If you can teach it, you understand it!

**Challenge:** Draw the fork/clone/push/PR workflow on paper. Visual learners often find this helps!
