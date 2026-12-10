# Start here

Getting your own corner of the playground takes five minutes, and you don't need to know git because Claude Code handles it for you.

## Before you start, you need three things

1. **Claude Code installed and logged in.** You set this up in White Belt. If running `claude --version` prints a number, you're good to go.
2. **A GitHub account.** Accounts are free at [github.com](https://github.com). Let an instructor know your username.
3. **An accepted invite.** Instructors add you to this repo so you can push to it. Check your email for the GitHub invite, or go to [github.com/andrewyu47/claude-dojo-playground/invitations](https://github.com/andrewyu47/claude-dojo-playground/invitations) and click **Accept**. It's the one step people forget, and without it your push will be denied.

## Step 1 — Clone the playground

Open your terminal (the one inside Cursor is fine) and run these commands.

```bash
cd ~/Desktop
git clone https://github.com/andrewyu47/claude-dojo-playground.git
cd claude-dojo-playground
```

Once it finishes cloning, open that folder in Claude Code by running `claude` inside it, or open the folder in Cursor and start Claude Code from there.

## Step 2 — Let Claude Code set you up

Choose a **handle** using only lowercase letters, numbers, and dashes, like `jordan`, `priya-k`, or `alex2`. Paste the prompt below into Claude Code with your handle filled in.

```
I just cloned the claude-dojo-playground repo and I'm a student in the
Claude Dojo. Read CLAUDE.md first, then set me up:

1. Make sure I'm on the latest main, then create my branch student/<HANDLE>.
2. Create my folder students/<HANDLE>/ with a short about-me.md that
   introduces me (ask me a couple of quick questions first).
3. Commit it and push my branch to GitHub.
4. Then tell me, in plain language, how to save and push new work as I go.

My handle is: <HANDLE>
```

When Claude Code finishes, your branch and folder are online. Refresh the repo page on GitHub and switch to your branch to see them.

## Step 3 — Play

You can build whatever you like inside `students/<your-handle>/`. If you want somewhere to start, all of these ideas come from the belt curriculum.

- Put a CSV in your folder and ask Claude Code to analyze it (you can try `starter-kit/sample-data.csv`).
- Take the fake resume in `starter-kit/` and tailor it to the fake job posting next to it.
- Ask Claude Code to build you an HTML page, like a portfolio or a dashboard, and open it in your browser.
- Write a `CLAUDE.md` about yourself inside your folder and watch the answers get more personal.

## Step 4 — Save your work (push)

When you make something you like, tell Claude Code to save it with this prompt.

```
Save my work: commit everything in my folder and push my branch.
```

If you'd rather run the commands yourself, use these instead.

```bash
git add students/<your-handle>
git commit -m "playing around"
git push
```

## If something goes wrong

| Problem | Fix |
|---|---|
| `push` says **permission denied** / 403 | You still need to accept the repo invite from step 3 of the prerequisites. |
| `push` is **rejected (non-fast-forward)** | You ended up on a branch someone else used. Ask Claude Code, "make me a fresh branch student/<handle>-2 and move my folder there." |
| You edited `main` or someone else's folder by accident | Ask Claude Code, "undo my changes outside students/<my-handle>/ and get me back on my own branch." You can't actually hurt `main` because it's protected. |
| Totally stuck | Raise your hand and an instructor or floating helper will unblock you in a minute. |

You can't break anything that matters here. Your branch belongs to you, so go make something.
