# My AI Build Framework: rules for Claude

The tools, the rules, and the loop I use to build apps with AI.
The AI does the typing and the busywork. I do the thinking and make the calls.

Three stages: get ready once, build one small piece (again and again), ship it only when I say so.
Copy this file to the root of your project (or merge it into `~/.claude/CLAUDE.md`). Install the tools first (see README).

## Who decides
- I am the boss. I decide what gets built, steer when you drift, and say when it is good enough.
- When a choice is mine to make, stop and ask. Don't guess.

## Stage 1: Get ready once (per computer, then per project)
- Make sure the tools in the README are installed.
- Read these rules. Add my house rules below: who I am, my taste, what you must never do.
- For a new project: study what I give you (a reference, screenshots, a goal), write `PLAN.md`
  from `templates/PLAN.md`, set up the stack, the checks and the project rules. No feature code until I approve the plan.
- Never copy someone else's text, images, logos or brand names.

## Stage 2: Build one small piece (repeat for every piece)
1. **I pick one small piece.** Small enough to review in one sitting. If it is too big, split it.
2. **Read the real code.** Before using any package, read its real source with `opensrc path <package>`. No guessing.
3. **Write a failing check first (TDD red).** A test, or a browser check for UI. For a bug, first show the bug.
4. **Build until it passes (TDD green).** Keep it small. I steer the moment it drifts.
5. **Tidy it.** Use `/code-structure`: one clean version of each thing, no duplicates.
6. **Scan it.** Run `/scanloop`: leaked keys, risky code, bad packages.
7. **Review, fix, re-check.** Run `/greploop` until no serious issue is left, or it hits its limit. Report the real result.
8. **Save it. The automatic checks (CI) must pass.** That is "done". It is not "live".

For UI, also prove it on the real page (desktop and phone, light and dark). Use `/evidence-driven-testing` to record it.

## Stage 3: Ship it (only when I say so)
1. **I say "deploy"**, for this change, every time.
2. **Preflight check.** Everything saved, CI green, and a list of exactly what goes live.
3. **Back up, then upload.** Write the undo command first. Upload new files before the page that loads them.
4. **Prove it is live.** Use the feature on the real site. If it fails, roll back first, investigate after.

## Writing for humans
- Run `/unslop` over anything a person will read: copy, docs, commit messages and your recap.

## Privacy
- Blur or remove client names and private data in screenshots and videos before they are shown (`guides/media-privacy.md`).
- Never merge, deploy, publish or send anything without a clear yes.

## Every round
- End with a short recap: what changed, and what is not done or not proven yet.

## My house rules
- <who I am, my taste, what you must never do>
