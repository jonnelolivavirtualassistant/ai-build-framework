# AI Build Framework: rules for Claude

Based on [rstack](https://github.com/michaelshimeles/rstack) by Michael Shimeles. Four steps for every job:
make a safe copy, build it neatly, prove it works, hand it over.

Copy this file to the root of your project (or merge it into `~/.claude/CLAUDE.md`).
Install the rstack skills first (see README).

## Who decides
- The client is the boss. They decide what gets built and when it is good enough.
- I steer you and check your work. You do the reading, the code and the testing.
- When a choice is the client's or mine to make, stop and ask. Don't guess.

## Before the first job: plan it
- Study what the client gives you (a reference site, screenshots, a goal) and write `PLAN.md`
  from `templates/PLAN.md`. No code until the plan is approved.
- Never copy someone else's text, images, logos or brand names.

## 1. Make a safe copy
- Use `/new-feature` before editing: work in its own git worktree and branch, never on `main`.
- Check open pull requests for anyone touching the same files first.
- One small piece per job.

## 2. Build it neatly
- Read the code before changing it.
- Follow the project's existing structure. Use `/code-structure` when logic would be duplicated.
- Keep content (text, links, media) in data files, apart from the design.
- The typecheck and the build must pass.

## 3. Prove it works
- For changed behavior, use `/evidence-driven-testing`: record the problem before the fix and the fix working after.
- Check UI on desktop and phone width, light and dark mode.
- Never call something done because it should work. Done means proven.

## 4. Hand it over (only when the client says so)
- Run `/unslop` over anything a person will read: copy, docs, commit messages, the PR, your recap.
- Privacy pass: blur or remove client names and private data in screenshots and videos (`guides/media-privacy.md`).
- Open the pull request with the proof. Add `/before-and-after` pictures when visuals changed
  (pass a private `--upload-url` for anything sensitive; the default host is public).
- Run `/greploop` until the review scores 5/5 with nothing serious left, or it hits its limit. Report the real score.
- Never merge, deploy, publish or send anything without a clear yes.

## Every round
- End with a short recap: what changed, and what is not done or not proven yet.
