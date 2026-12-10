# Claude Dojo Playground

This is the shared sandbox for the Claude Dojo intensive. After cloning it, you work on your own branch and build whatever you want inside your own folder. Around 70 people use this repo at once, and the rules below keep everyone out of each other's way.

## The one big idea

**Everyone works on their own branch and in their own folder.** Nobody pushes to `main`. Since everyone pushes only their own `student/<your-handle>` branch, pushes never collide, leaving you a corner of the repo where you can break and rebuild things to show off.

```
main                     <- read-only starter content (instructors only)
student/jordan           <- Jordan's branch  -> students/jordan/
student/priya            <- Priya's branch    -> students/priya/
student/alex             <- Alex's branch      -> students/alex/
...70+ branches, zero collisions
```

## Golden rules

1. **Stay on your branch.** Work on `student/<your-handle>`, and never push to `main`.
2. **Stay in your folder.** Keep your work inside `students/<your-handle>/`, and don't edit the starter content or anyone else's folder.
3. **Push often.** Think of pushing as "save to the cloud." You can do it whenever you make something you like.
4. **You cannot break anything.** At worst, you delete your branch and start over, because the starter content on `main` is protected.

## Quick start

If you're new here, open **[START-HERE.md](START-HERE.md)** and follow it. In short, there are four steps.

1. Clone this repo.
2. Open it in Claude Code and paste in the setup prompt from START-HERE.
3. Build things inside `students/<your-handle>/`.
4. Push whenever you want to save your work.

## What's in here

| Folder | What it's for |
|---|---|
| `students/` | Each person gets one folder here, including you, and `EXAMPLE-jordan/` shows the shape. |
| `starter-kit/` | Read-only sample data and prompts to play with, plus a fake resume and job posting. Copy whatever you want into your own folder. |
| `instructor/` | Scripts and notes for the people running the event, covering tasks like adding students and resetting afterward. |
| `CLAUDE.md` | Context that Claude Code reads automatically so it knows the playground rules. |

Have fun in here, and feel free to make a mess in your own corner.
