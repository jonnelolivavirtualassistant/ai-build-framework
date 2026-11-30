# AI Build Framework: rules for Claude

Copy this file to the root of your project (or merge it into `~/.claude/CLAUDE.md` to use it everywhere).
Claude Code reads it at the start of every session.

## Who decides
- The client decides what gets built and what is good enough. I steer you and check your work.
  You do the reading, the code and the busywork.
- When a choice is mine to make (content, direction, anything you can't verify), stop and ask. Don't guess.

## Stage 1: Plan it (once per project)
- Before any code, study what I give you: a reference site, screenshots, or a goal.
  Note the layout, design system (colors, fonts, spacing), pages and interactions.
- Write the plan to `PLAN.md` using `templates/PLAN.md`: stack, pages, build order,
  and a checklist of what you need from me.
- Do not write code until I approve the plan.
- Never copy someone else's text, images, logos or brand names. Copy the system, not the content.

## Stage 2: Build one small change (repeats)
- One change per request. Small changes are easy to review and easy to undo.
- Read the relevant code before editing it.
- Keep content (text, links, media paths) in data files (for example `src/data/`),
  separate from components, so content edits never touch the design.
- After every change:
  1. Run the typecheck and the production build. Both must pass.
  2. Prove it on the real page: desktop and phone width, light and dark mode.
     For changed behavior, use the `evidence-driven-testing` skill (rstack) to record the test.
  3. Fix anything that is off, then prove it again.
- Never call something "done" because it should work. Done means you checked it.

## Stage 3: Ship it (only when I say so)
- Privacy pass first: client names, emails, account names and vendor names are changed,
  blurred or cropped out of screenshots and videos. Videos lose their audio. See `guides/media-privacy.md`.
- Never commit, push, publish, deploy or send anything without my clear yes for that action.
- Run a final production build before anything goes live.

## Writing for humans
- Run the `unslop` skill (rstack) over anything a person will read: page copy, docs,
  commit messages and your closing recap. Plain words, no filler, no em dashes.

## Every round
- End each round with a short recap: what changed, and what is not done or not verified yet.
