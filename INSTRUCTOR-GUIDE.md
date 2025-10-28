# Instructor Guide: Git Collaboration Exercise

This guide will help you run the Epic Dodgeball Rules collaboration exercise with your students.

## Overview

**Duration:** 45-60 minutes
**Level:** Beginner (assumes basic Git knowledge from git-github-basics tutorial)
**Class Size:** Works with any size
**Goal:** Teach fork workflow, pull requests, merge conflicts, and upstream sync

## Learning Objectives

By the end of this exercise, students will be able to:

1. Fork a repository and clone their fork
2. Make changes and create commits
3. Submit a pull request
4. Resolve merge conflicts
5. Sync their fork with upstream changes

## Pre-Class Setup (15 minutes before class)

### 1. Use the Existing Repository

The exercise repository is already set up and ready to use:

**Repository URL:** `https://github.com/corylanou/git-dodgeball`

This repo contains:
- `dodgeball-rules.md` - The file students will edit
- `README.md` - Complete student instructions
- `GIT-TERMINOLOGY.md` - Git terms explained with analogies
- `INSTRUCTOR-GUIDE.md` - This guide

### 2. Share the Repository Link

- Post the repo URL where students can access it: `https://github.com/corylanou/git-dodgeball`
- Students will fork this repo to create their own copies

### 3. Test the Exercise

- Fork your own repo (from a different account if possible)
- Walk through the steps to ensure everything works
- This also gives you a test PR to merge first

## Class Timeline

### Introduction (5 minutes)

**Topics to cover:**

- Quick review: What is Git? What is GitHub?
- Today's goal: Learn to collaborate using forks and pull requests
- Real-world context: This is how open source works!
- The challenge: Everyone will edit the same file (merge conflicts!)

**Key points:**

- "Merge conflicts aren't errors - they're Git asking for help"
- "This is how developers collaborate on projects worldwide"
- "By the end, we'll have an epic dodgeball rules document with everyone's ideas"

### Demo: Fork Workflow (10 minutes)

**Live demo the complete workflow:**

1. Fork the repository
2. Clone the fork
3. Add upstream remote
4. Edit dodgeball-rules.md (add a silly rule)
5. Commit and push
6. Create a pull request
7. Merge your own PR (this becomes the baseline)

**While demoing, explain:**

- Fork vs Clone: "Fork makes a copy on GitHub, clone makes a copy on your computer"
- Origin vs Upstream: "Origin is your fork, upstream is the original repo"
- Why we set up upstream: "So we can sync changes later"

### Students Fork and Clone (10 minutes)

**Students follow Part 1 of README.md**

**Circulate and help with:**

- Finding the fork button
- Using correct GitHub username in URLs
- Setting up the upstream remote
- Opening terminal/command prompt in correct directory

**Common issues:**

- Students clone the original repo instead of their fork
- Typos in repository URLs
- Not being logged into GitHub

**Pro tip:** Have them run `git remote -v` to verify origin and upstream

### Students Add Rules and Create PRs (10-15 minutes)

**Students follow Parts 2-4 of README.md**

**Encourage creativity!** Walk around and see what rules they're adding.

**Watch for:**

- Students editing the wrong line (some might add at the end)
- Students forgetting to save the file
- Students not committing before pushing
- Students pushing to the wrong remote

**Checkpoint:** Once you see 3-4 pull requests, move to the next phase

### The Big Reveal: Merge Conflicts! (10-15 minutes)

This is the teaching moment!

#### Step 1: Merge the First PR

- **Show the PR on screen**
- Point out: "No conflicts! This is what a clean merge looks like"
- Merge it with a comment: "Great rule! Merged! 🎉"
- **Important:** Leave other PRs open (don't merge yet)

#### Step 2: Show the Conflict

- **Open a second PR on screen**
- Point out the conflict message: "This branch has conflicts that must be resolved"
- Explain: "This happened because both PRs tried to change line 6"

#### Step 3: Demo Resolution (Option 1: Student Resolves)

**Best approach for learning:**

1. Ask the student whose PR has the conflict to follow Part 5
2. Walk them through it step by step on screen share if possible
3. Have the class follow along

**Walk through:**

```bash
git fetch upstream
git merge upstream/main
# Conflict appears!
```

**Open the file together:**

```markdown
<<<<<<< HEAD
6. Doing a cartwheel makes you invincible for 5 seconds
=======
6. If you spell 'dodgeball' backwards while catching, everyone is back in
>>>>>>> upstream/main
```

**Explain the markers:**

- `<<<<<<< HEAD` = your changes
- `=======` = divider
- `>>>>>>> upstream/main` = their changes

**Resolve together:**

```markdown
6. If you spell 'dodgeball' backwards while catching, everyone is back in
7. Doing a cartwheel makes you invincible for 5 seconds
```

**Complete the resolution:**

```bash
git add dodgeball-rules.md
git commit -m "Resolve merge conflict with upstream"
git push origin main
```

**Merge the PR!** Celebrate!

### Students Resolve Their Conflicts (10-15 minutes)

**Now it's their turn:**

- Merge 2-3 more PRs, creating conflicts for remaining students
- Have students follow Part 5 independently
- Circulate and help

**Common stumbling blocks:**

- Forgetting to remove conflict markers
- Deleting someone else's rule instead of keeping both
- Not staging the file after resolving
- Trying to commit without resolving first

**Pro tip:** Use `git status` to see if conflicts remain

### Wrap Up: Sync Forks (5 minutes)

**After all PRs are merged:**

- Show the final dodgeball-rules.md with all rules
- Have students sync their forks (Part 6)
- Everyone should now have the complete list!

**Celebrate:**

- Read through some of the creative rules
- Acknowledge that everyone successfully collaborated
- Point out: "This is exactly how open source works!"

## Tips for Success

### Before Class

- Test the entire workflow yourself
- Have the repo URL ready to share
- Consider recording a quick video demo as backup

### During Class

- Use `git status` as your diagnostic tool
- Encourage students to help each other
- Don't rush the conflict resolution demo
- Celebrate small wins (first fork, first PR, first conflict resolved)

### Pacing

- **Fast pace:** Skip some PRs, just demo a few conflicts
- **Slow pace:** Merge PRs one at a time, help everyone resolve
- **Mixed abilities:** Pair advanced students with beginners

### If Things Go Wrong

**Students are completely lost:**

- Have them close everything and start fresh
- Re-clone their fork
- Walk through it step-by-step together

**Too many conflicts at once:**

- Merge several PRs quickly to reduce the backlog
- Some students can practice on the resolved version

**Time running short:**

- Skip the fork sync step (Part 6)
- Focus on getting everyone through at least one conflict resolution

## Common Questions

### "Why can't students just edit line 7, 8, 9, etc?"

That wouldn't create conflicts! The goal is for everyone to learn conflict resolution, which only happens when multiple people edit the same lines.

### "What if someone adds their rule at the end instead?"

Their PR will merge cleanly - that's fine! Point out that they avoided a conflict by editing a different part of the file. Still a learning moment.

### "Should I create separate branches for each student?"

No - this exercise specifically uses the fork workflow, which is how external contributors work on open source projects. Branches are for a different lesson.

### "Can we do this without forking?"

You could, but forking teaches a crucial open source skill. If you must skip forking, have everyone clone the same repo and work on separate branches instead.

## Variations

### Easier Version

- Add rules as #7, #8, #9 (no conflicts)
- Focus just on fork and PR workflow
- Save conflict resolution for another day

### Harder Version

- Have students create feature branches
- Require 2 rules per student (more conflicts)
- Add a CONTRIBUTORS.md file everyone must edit

### Different Theme

If dodgeball doesn't resonate, use:

- Pizza toppings ranking
- Favorite video game moves
- Superhero powers
- Custom Minecraft rules
- House rules for board games

Just make sure everyone edits the same line!

## Assessment Ideas

**Participation Check:**

- Did they successfully fork?
- Did they create a PR?
- Did they resolve at least one conflict?

**Understanding Check:**

Ask students to explain:

- What is the difference between origin and upstream?
- Why did conflicts happen?
- When would you use fork workflow in real projects?

**Extension:**

- Have students contribute to a real open source project
- Practice reviewing each other's PRs
- Add branch protection rules and status checks

## Troubleshooting Reference

| Problem | Solution |
|---------|----------|
| Can't push | Check they're pushing to origin (their fork), not upstream |
| Wrong repo | Check URL has their username, not yours |
| Can't find fork button | Must be logged into GitHub |
| Conflict won't resolve | Check for remaining `<<<<<<<`, `=======`, `>>>>>>>` markers |
| Changes disappeared | Check `git log` - probably on wrong branch |
| "Everything up to date" | They probably didn't commit first |
| VS Code Git view confusing | Teach command line first, then show VS Code |

## Post-Class Follow-Up

**Suggested homework:**

- Find an open source project and read their CONTRIBUTING.md
- Fork a real repository and explore it
- Write a reflection: "What surprised you about merge conflicts?"

**Next lesson connections:**

- Feature branch workflow
- Code review process
- Git rebasing
- Pull request templates

## Resources

- [GitHub's Fork and Pull Request Guide](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests)
- [Git Branching Tutorial](https://learngitbranching.js.org/)
- [Oh My Git!](https://ohmygit.org/) - Visual Git learning game

## Final Notes

This exercise works best when you embrace the chaos! Conflicts will happen, students will get confused, and that's all part of the learning. Stay positive, emphasize that this is normal, and celebrate when they successfully resolve their first conflict.

The goal isn't perfection - it's building confidence in collaborative Git workflows.

Have fun, and may your dodgeball rules be epic! 🏐
