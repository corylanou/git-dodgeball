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

## Choose Your Path

You can complete this exercise using **either**:

- 🖥️ **Command Line (CLI)** - Use Git commands in your terminal (recommended for learning)
- 🌐 **GitHub Web Interface** - Do everything in your browser (easier if Git isn't installed)

Both paths teach you the same concepts! Pick whichever you're comfortable with.

---

## Step-by-Step Instructions

### Part 1: Fork the Repository

**Everyone does this the same way:**

1. **Make sure you're logged into GitHub**
2. **Visit:** https://github.com/corylanou/git-dodgeball
3. **Click the "Fork" button** (top right corner of the page)
4. **Click "Create fork"** - This creates your own copy under your GitHub account
5. **You'll be redirected to your fork:** `https://github.com/YOUR-USERNAME/git-dodgeball`

✅ **Success!** You now have your own copy of the repository.

---

### Part 2: Add Your Custom Rule

#### 🖥️ Option A: Using Command Line

1. **Clone your fork to your computer**

   ```bash
   git clone https://github.com/YOUR-USERNAME/git-dodgeball.git
   cd git-dodgeball
   ```

   Replace `YOUR-USERNAME` with your actual GitHub username

2. **Set up the upstream remote** (so you can sync later)

   ```bash
   git remote add upstream https://github.com/corylanou/git-dodgeball.git
   ```

3. **Open the file in your editor**

   ```bash
   code dodgeball-rules.md  # Opens in VS Code
   # OR just open the file in any text editor
   ```

4. **Edit line 6** - Replace `(Add your custom rule here!)` with your creative rule

5. **Save the file**

6. **Stage your changes**

   ```bash
   git add dodgeball-rules.md
   ```

7. **Commit with a message**

   ```bash
   git commit -m "Add custom dodgeball rule: [brief description]"
   ```

8. **Push to your fork**

   ```bash
   git push origin main
   ```

9. **Continue to Part 3** to create your pull request

#### 🌐 Option B: Using GitHub Web Interface

1. **Go to your fork** (should be at `https://github.com/YOUR-USERNAME/git-dodgeball`)

2. **Click on `dodgeball-rules.md`** in the file list

3. **Click the pencil icon (✏️)** on the right side to edit the file

4. **Edit line 6** - Replace `(Add your custom rule here!)` with your creative rule
   - Be creative! Examples:
     - "If you catch a ball while doing a backflip, your whole team is back in"
     - "Every 2 minutes, all balls turn into water balloons"
     - "Players can form a human shield by holding hands"

5. **Scroll down to "Commit changes"**

6. **Add a commit message** like: `Add custom dodgeball rule: [brief description]`

7. **Select "Commit directly to the main branch"**

8. **Click "Commit changes"**

9. **Continue to Part 3** to create your pull request

---

### Part 3: Create a Pull Request

**Everyone does this the same way (via GitHub web interface):**

1. **Go to your fork on GitHub**
   - Visit: `https://github.com/YOUR-USERNAME/git-dodgeball`

2. **You should see a yellow banner** saying "This branch is 1 commit ahead"
   - Click the **"Contribute"** button
   - Click **"Open pull request"**

3. **Fill in the PR details:**
   - **Base repository:** should show `corylanou/git-dodgeball` (the original)
   - **Head repository:** should show `YOUR-USERNAME/git-dodgeball` (your fork)
   - **Title:** "Add custom rule: [brief description]"
   - **Description:** Explain your rule in a sentence or two

4. **Click "Create pull request"**

5. **Wait for your instructor** to review and merge

✅ **Success!** You've submitted your first pull request!

---

### Part 4: Handle Merge Conflicts (If You Get One)

If your instructor has already merged other pull requests, you'll need to resolve conflicts! This is the learning moment - don't skip it!

#### 🖥️ Option A: Using Command Line

1. **Fetch the latest changes from the original repo**

   ```bash
   git fetch upstream
   ```

2. **Try to merge those changes into your branch**

   ```bash
   git merge upstream/main
   ```

3. **If you see a conflict message**, Git will tell you which files have conflicts

4. **Open `dodgeball-rules.md`** - Look for conflict markers:

   ```markdown
   <<<<<<< HEAD
   6. Your rule here
   =======
   6. Someone else's rule
   >>>>>>> upstream/main
   ```

5. **Resolve the conflict** by editing the file:
   - Keep BOTH rules!
   - Remove the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
   - Renumber so both rules are included:

     ```markdown
     6. Someone else's rule
     7. Your rule here
     ```

6. **Stage the resolved file**

   ```bash
   git add dodgeball-rules.md
   ```

7. **Complete the merge**

   ```bash
   git commit -m "Resolve merge conflict with upstream"
   ```

8. **Push the resolution**

   ```bash
   git push origin main
   ```

9. **Your pull request updates automatically!** Check it on GitHub.

#### 🌐 Option B: Using GitHub Web Interface

1. **GitHub will show "This branch has conflicts"** on your pull request

2. **Click "Resolve conflicts"** button on the PR page

3. **You'll see the conflict in the editor:**

   ```markdown
   <<<<<<< YOUR-USERNAME:dodgeball-rules.md
   6. Your rule here
   =======
   6. Someone else's rule
   >>>>>>> main
   ```

4. **Edit directly in the web editor:**
   - Keep BOTH rules!
   - Remove the conflict markers
   - Renumber the rules:

     ```markdown
     6. Someone else's rule
     7. Your rule here
     ```

5. **Click "Mark as resolved"**

6. **Click "Commit merge"**

7. **Your PR is now updated and ready to merge!**

---

### Part 5: Sync Your Fork (After Your PR is Merged)

Once your instructor merges your PR, sync your fork to get everyone's rules!

#### 🖥️ Option A: Using Command Line

1. **Fetch and merge the latest changes**

   ```bash
   git fetch upstream
   git merge upstream/main
   ```

2. **Push to your fork to update it**

   ```bash
   git push origin main
   ```

3. **Check the file** - you should now see everyone's rules!

#### 🌐 Option B: Using GitHub Web Interface

1. **Go to your fork:** `https://github.com/YOUR-USERNAME/git-dodgeball`

2. **Click "Sync fork"** button (appears when your fork is behind)

3. **Click "Update branch"**

4. **View the file** - click on `dodgeball-rules.md` to see everyone's rules!

---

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
