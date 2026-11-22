# Agent guide

- Read the newest `docs/handoff-log.md` entry and `docs/decisions.md` before starting. Record changes,
  verification and next steps in the handoff before finishing.
- Each component is an independent repository. Commit files only to their owning repository, and only
  commit or push when instructed. Every app must build from its own clone; no parent or sibling build inputs.
- Use one new worktree per task inside the owning repo: `.codex/worktrees/<task>` for Codex,
  `.claude/worktrees/<task>` for Claude. Never reuse a worktree or touch another agent's work.
- Check disk space before creating a worktree (`bin/dev space` when available, otherwise `df -h .`).
- Keep Xcode output inside the task worktree with `-derivedDataPath .derivedData`. Use Gradle's normal
  `build/` folders and shared Gradle home/SDK; never copy an SDK or make a cache home per worktree.
- After opening a merge/pull request, commit and push the handoff with its URL, branch and validation results.
  Once the request matches the pushed HEAD and the worktree is clean and inactive, remove that task's worktree
  and its build output promptly. Keep the local and remote branch for review follow-ups. Move the session out
  of the worktree first. Use `bin/dev project clean` (or the workspace helper's `clean` command) to check removal.
  `--preview` shows tasks with disk estimates; select only your own. An open or merged PR must match your HEAD;
  source status alone does not prove a task is safe to remove. Keep review branches after cleanup.
- If cleanup is blocked, keep the worktree and report its path and reason. For paused work, remove only your
  inactive task's reproducible output using cleanup's build-only option; keep the source worktree.
- Address review feedback in a fresh worktree from the same branch, push it, and repeat cleanup. Never remove
  another agent's worktree, unpushed work, shared caches, global DerivedData, SDKs or simulators wholesale.
- Do not run Mac builds, tests, simulators or emulators while Dexter is gaming. Stop only devices and daemons
  you started. An Android emulator needs Dexter's OK for this session; at most one per machine.
- Secrets stay outside the development workspace. Never read or print tokens, keys or keyrings.
- Use mise for runtime versions and Homebrew/Brewfiles for system tools. On a setup failure, run the workspace
  `doctor` first and report sign-ins, installers or sudo steps Dexter must handle.
- On Linux, mockups are HTML files in their owning repository; publish no claude.ai Artifacts.

## This repository

- **Everything here is public.** GitHub Pages publishes `main` as soon as it's pushed. Never put the app's source,
  its car content, personal details or anything private here.
- Plain HTML and one stylesheet: no build step, no scripts, no web fonts, nothing loaded from another site.
- The privacy policy must stay true to what the app does (see `README.md`). Check pages light and dark, at phone
  width (375 px) and desktop width.
