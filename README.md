# Git Collaboration Exercise: Epic Dodgeball Rules

Learn Git collaboration by contributing to a shared dodgeball rules document!

## 📺 Watch This First (2 minutes)

Before you start, watch this super quick video to understand the basics:

**Git Explained in 100 Seconds** by Fireship
👉 https://youtu.be/hwP7WQkmECE

It's only 1 minute 40 seconds and covers exactly what you need: git init, staging files, commits, branches, and merging. Trust us - it makes everything click!

## New to Git Terms?

If words like "fork," "clone," "upstream," or "pull request" are confusing, check out [GIT-TERMINOLOGY.md](GIT-TERMINOLOGY.md) first! It explains all these terms using real-world analogies that make sense.

**Quick definitions:**

- **Fork** = Make your own copy on GitHub (like "Make a copy" in Google Docs)
- **Clone** = Download a repo to your computer
- **Commit** = Save your changes with a description
- **Push** = Upload your changes to GitHub
- **Pull Request** = Ask to merge your changes into the original
- **Merge Conflict** = When two people edit the same thing (you choose what to keep)

## What You'll Learn

- How to fork a repository
- How to make changes and commit them
- How to create a pull request
- How to resolve merge conflicts
- How to sync your fork with the original repo

## The Mission

Add your own creative dodgeball rule to our Epic Dodgeball Rules document. Since everyone will be adding their rule as #6, you'll learn how to handle merge conflicts when multiple people edit the same file!

## Step-by-Step Instructions

### Part 1: Fork and Clone

1. **Fork the repository**
   - Click the "Fork" button at the top right of this repository
   - This creates your own copy of the repo under your GitHub account

2. **Clone your fork**

   ```bash
   git clone https://github.com/YOUR-USERNAME/git-dodgeball.git
   cd git-dodgeball
   ```

   Replace `YOUR-USERNAME` with your actual GitHub username

3. **Set up the upstream remote** (so you can sync later)

   ```bash
   git remote add upstream https://github.com/corylanou/git-dodgeball.git
   ```

### Part 2: Add Your Custom Rule

1. **Open the file**
   - Open `dodgeball-rules.md` in VS Code or your favorite editor

2. **Add your rule**
   - Find line 6 where it says `(Add your custom rule here!)`
   - Replace it with your own creative dodgeball rule
   - Be creative! Examples:
     - "If you catch a ball while doing a backflip, your whole team is back in"
     - "Every 2 minutes, all balls turn into water balloons"
     - "Players can form a human shield by holding hands"

3. **Save the file**

### Part 3: Commit and Push

1. **Check what changed**

   ```bash
   git status
   git diff
   ```

2. **Stage your changes**

   ```bash
   git add dodgeball-rules.md
   ```

3. **Commit with a descriptive message**

   ```bash
   git commit -m "Add custom dodgeball rule: [brief description of your rule]"
   ```

4. **Push to your fork**

   ```bash
   git push origin main
   ```

### Part 4: Create a Pull Request

1. **Go to your fork on GitHub**
   - Visit `https://github.com/YOUR-USERNAME/git-dodgeball`

2. **Click "Contribute" then "Open pull request"**

3. **Fill in the PR details**
   - Title: "Add custom rule: [brief description]"
   - Description: Explain your rule in a sentence or two

4. **Click "Create pull request"**

5. **Wait for your instructor** to review and merge

### Part 5: Handle Merge Conflicts (If You Get One)

If your instructor has already merged other pull requests, you'll need to resolve conflicts!

1. **Fetch the latest changes**

   ```bash
   git fetch upstream
   ```

2. **Try to merge upstream changes**

   ```bash
   git merge upstream/main
   ```

3. **If you see a conflict message:**
   - Open `dodgeball-rules.md`
   - Look for conflict markers:

     ```markdown
     <<<<<<< HEAD
     6. Your rule here
     =======
     6. Someone else's rule
     >>>>>>> upstream/main
     ```

4. **Resolve the conflict**
   - Keep BOTH rules!
   - Remove the conflict markers
   - Renumber the rules so both are included:

     ```markdown
     6. Someone else's rule
     7. Your rule here
     ```

5. **Stage the resolved file**

   ```bash
   git add dodgeball-rules.md
   ```

6. **Complete the merge**

   ```bash
   git commit -m "Resolve merge conflict with upstream"
   ```

7. **Push the resolution**

   ```bash
   git push origin main
   ```

8. **Update your pull request** (it updates automatically!)

### Part 6: Sync Your Fork (After Everything is Merged)

Once your PR is merged, sync your fork with the latest changes:

1. **Fetch and merge**

   ```bash
   git fetch upstream
   git merge upstream/main
   ```

2. **Push to your fork**

   ```bash
   git push origin main
   ```

3. **Check the file** - you should now see everyone's rules!

## Common Issues & Solutions

### "Why can't I push?"

- Make sure you're pushing to YOUR fork, not the original repo
- Check that you've committed your changes first: `git status`

### "I'm in my instructor's repo, not my fork!"

- Look at the URL - it should have YOUR username
- Click your profile picture and select your fork from the dropdown

### "My pull request says 'conflicts must be resolved'"

- Follow Part 5 above to resolve the conflicts
- Don't worry, this is expected and part of the learning!

### "I accidentally edited the wrong file"

- No problem! Just `git checkout dodgeball-rules.md` to undo changes
- Or commit what you have and start fresh on a new branch

## Tips for Success

- Read the instructions carefully before starting
- Use `git status` frequently to see where you are
- Don't be afraid of merge conflicts - they're normal!
- Ask for help if you get stuck
- Have fun with your custom rules!

## What's Next?

After this exercise, you'll know how to:

- Contribute to open source projects
- Collaborate with teammates on shared code
- Handle merge conflicts like a pro
- Keep your fork in sync with upstream changes

These are essential skills for any developer. Great job!
