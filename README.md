# DATA 271: Git Collaboration Demo (Spring 2027)

In this activity you will edit one line of a shared passage and send your edit to the class repository as a pull request (PR). You will do it twice: first in the browser, then from the JupyterHub terminal.

You will:
- fork a repository
- commit a change on a branch
- open a pull request
- clone your fork in JupyterHub
- commit and push from the terminal

---

## Rules (important!)

- You will edit one line in `lines.txt`: your assigned line.
- Keep the line number at the start of your line.
- You can use whatever flair you want in your edit, however, please try to keep the original context of the passage.
- Do not change any other line, and do not remove the blank lines between the numbered lines.

If two people edit the same line, the second pull request gets a merge conflict!

## Before you start

You need a GitHub account (go to https://github.com and click **Sign up**) and your assigned line number.

---

# Part 1: in the browser

No terminal and no token in this part.

## Step 1: Open the file

Open the class repository in your browser:

    https://github.com/emoochangu/git_demo_s27

Click `lines.txt`.

## Step 2: Edit your line

Click the pencil icon at the top right of the file (**Edit this file**).

GitHub says you need to fork this repository to propose changes. Click **Fork this repository**. A fork is your own copy of the repository, under your account.

Find your line number and change that line. Edit ONLY that line.

## Step 3: Commit your change

Click **Commit changes...** (top right).

Write a commit message that says what you changed:

    Edit line X

Click **Propose changes**.

## Step 4: Open the pull request

GitHub shows your change: the old line in red, the new line in green.

Click **Create pull request**, check the title, and click **Create pull request** again.

You should see: a page in the class repository that says you want to merge 1 commit into `emoochangu:main` from `YOUR_GITHUB_USERNAME:patch-1`.

### What just happened

| Word | What GitHub did for you |
|------|-------------------------|
| **fork** | made your own copy of the repository |
| **branch** | made a branch called `patch-1` in your fork, so `main` stays as it was |
| **commit** | saved your edit on that branch, with your message |
| **pull request** | asked the owner of the class repository to merge your branch |

---

# Part 2: from the JupyterHub terminal

Now you make a second edit to the same line with git commands. Your pull request will update by itself.

## Step 5: Open a terminal in JupyterHub

In JupyterHub:

    File → New → Terminal

Go to your home folder and check that git is there:

    cd ~
    git --version

## Step 6: Tell git who you are (one time only)

Git needs a name and an email to make commits. This does not send email. It is stored in your commit history.

    git config --global user.name "Your Name"
    git config --global user.email "your@email.com"

## Step 7: Make a token

GitHub does NOT accept your account password in the terminal. It wants a personal access token.

On GitHub:

1. Click your profile picture (top right), then **Settings**.
2. At the bottom of the left menu, click **Developer settings**.
3. Click **Personal access tokens**, then **Tokens (classic)**.
4. Click **Generate new token**, then **Generate new token (classic)**.
5. Note: `data271 demo`. Expiration: `7 days`.
6. Tick ONE box: `public_repo` (it is under `repo`).
7. Click **Generate token** and copy the token (it starts with `ghp_`). You cannot see it again, so keep this tab open.

Back in the terminal, ask git to remember the token for two hours:

    git config --global credential.helper 'cache --timeout=7200'

## Step 8: Clone YOUR fork (not the class repo)

Replace YOUR_GITHUB_USERNAME with your GitHub username:

    git clone https://github.com/YOUR_GITHUB_USERNAME/git_demo_s27.git
    cd git_demo_s27
    ls

You should see:

    README.md  lines.txt

## Step 9: Switch to your branch

List the branches:

    git branch -a

You should see `remotes/origin/patch-1`: the branch GitHub made in Part 1. Switch to it:

    git checkout patch-1

(If yours has another name, such as `patch-2`, use that name.)

## Step 10: Edit your line again

In the file browser on the left, open the folder `git_demo_s27` and click `lines.txt`.

Change your line one more time. Edit ONLY that line. Save the file.

Check what git sees:

    git status
    git diff

(`git diff` shows the old line in red and the new line in green. Press `q` if it does not return to the prompt.)

## Step 11: Commit your change

    git add lines.txt
    git commit -m "Edit line X again"

## Step 12: Push to GitHub

    git push

Git asks two things:

- **Username:** your GitHub username
- **Password:** paste your token. You will not see any text, but it is there! Press Enter.

## Step 13: Look at your pull request

Go back to your pull request in the browser and refresh the page.

You should see: two commits. A pull request follows its branch, so every push to the branch shows up in it.

If your pull request was already merged, GitHub shows a **Compare & pull request** button on your fork instead. Click it to open a second pull request.

---

## If you finish early

    git log --oneline -5
    git checkout main
    cat lines.txt
    git checkout patch-1
    cat lines.txt

Your edit is on `patch-1` and not on `main`. That is what a branch is for.

## If something goes wrong

| What you see | What to do |
|--------------|------------|
| `Authentication failed` or `Support for password authentication was removed` | You typed your account password. Paste the token from Step 7. |
| `Permission ... denied` or `403` when you push | You cloned the class repo, not your fork. Check with `git remote -v`, then repeat Step 8 with your username. |
| `Please tell me who you are` | Do Step 6, then commit again. |
| `pathspec 'patch-1' did not match` | Your branch has another name. Look at `git branch -a`. |
