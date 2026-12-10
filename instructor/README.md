# Instructor guide

Here is what you need to run the playground for ~70 people.

## The access reality (read this first)

Students push their own branch (`student/<handle>`), so every one of them needs write access to this repo. There isn't a workaround for GitHub auth here, and you have three ways to grant access, starting with the easiest.

1. **Bulk-add collaborators, which is what these scripts do.** Collect GitHub usernames and run `add-students.sh`. Each student gets an invite they have to accept, which is the #1 forgotten step. This works up to ~100 people on a personal repo.
2. **A GitHub Organization with one team that has write access.** Put this repo in an org and add all the students to a single team. It is cleaner for recurring cohorts, though each person still has to accept the org invite.
3. **GitHub Classroom.** This is built for classrooms and handles access automatically, but the setup is heavier and nudges you toward per-student repos instead of one shared repo. Use it if you run this often.

These scripts assume option 1.

## Before the event

1. **Create the repo and protect `main`** (already done if Andrew ran `setup.sh`).
   ```bash
   ./instructor/setup.sh
   ```
   Running this creates `andrewyu47/claude-dojo-playground` and pushes `main`, with protection turned on so students push their own branch rather than pushing to `main` directly.

2. **Collect GitHub usernames.** The easiest way is a Google Form asking for "your GitHub username" sent out with the pre-work. Paste the results into `instructor/usernames.txt`, one per line.

3. **Add everyone.**
   ```bash
   ./instructor/add-students.sh instructor/usernames.txt
   ```
   You can re-run this whenever late sign-ups trickle in, since it skips anyone already added.

4. **Tell students to accept the invite.** They can use the email link or visit https://github.com/andrewyu47/claude-dojo-playground/invitations (put that on a slide). Half of your support questions on the day will be "my push is denied" from someone who hasn't accepted the invite.

## During the event

- Students follow `START-HERE.md` to clone, paste the Claude Code setup prompt, build in their folder, and push.
- For floating helpers, the two failure modes are an unaccepted invite (403 on push) and a reused handle (non-fast-forward push). Fix a reused handle by making a fresh `student/<handle>-2` branch.
- Watch the branch list at https://github.com/andrewyu47/claude-dojo-playground/branches fill up. It makes a fun live "look what everyone's making" wall.

## After the event

See `RESET.md` to wipe the student branches for a clean start with the next cohort, or to archive the repo as a snapshot.
