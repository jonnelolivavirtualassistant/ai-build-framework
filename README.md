# AI Build Framework

The loop I use to build websites, tools and automations for clients with **Claude Code**.
The client makes every call, Claude does the heavy lifting, and every piece is proven on the real page before the client sees it.

Built on [rstack](https://github.com/michaelshimeles/rstack) by Michael Shimeles: plan, build, prove, ship.

My own portfolio was built this way.

## Three stages

| Stage | When | Who does what |
|---|---|---|
| **01 Plan it** | once per project | **Client:** shares the goal and an example. **Claude:** studies it. **Me:** write `PLAN.md`. **Client:** approves. |
| **02 Build and prove one piece** | repeats for every piece | **Client:** asks for a change (a screenshot and a note). **Claude:** reads the code, makes the change. **Auto:** typecheck and build. **Claude:** proves it on the real page (`evidence-driven-testing`). **Me:** check it. **Client:** reviews. |
| **03 Ship it** | only when the client says so | **Claude:** privacy pass and plain-words pass (`unslop`). **Client:** gives the go-ahead. **Auto:** production build. |

## What's inside

```
ai-build-framework/
├── CLAUDE.md                     The rules Claude follows (the whole framework in one page)
├── templates/PLAN.md             The plan Claude fills in before any code
├── checklists/every-change.md    What "done" means for each change
├── checklists/before-shipping.md The last checks before anything goes live
├── guides/media-privacy.md       FFmpeg and Python commands to blur, crop and mute client media
└── examples/.claude/launch.json  Lets the Claude desktop app start your dev server and preview it
```

## Set it up

**Easiest: type this to Claude Code inside your project**

```
Clone https://github.com/jonnelolivavirtualassistant/ai-build-framework, read its README and CLAUDE.md, and set it up in this project for me.
```

**Or by hand**

```bash
git clone https://github.com/jonnelolivavirtualassistant/ai-build-framework
cp ai-build-framework/CLAUDE.md your-project/CLAUDE.md
cp -r ai-build-framework/templates ai-build-framework/checklists ai-build-framework/guides your-project/
```

Windows PowerShell:

```powershell
git clone https://github.com/jonnelolivavirtualassistant/ai-build-framework
Copy-Item ai-build-framework\CLAUDE.md your-project\CLAUDE.md
Copy-Item -Recurse ai-build-framework\templates, ai-build-framework\checklists, ai-build-framework\guides your-project\
```

Optional: copy `examples/.claude/launch.json` into your project's `.claude/` folder and change the command and port
to match your dev server, so Claude can open the page in the desktop app's built-in browser.

## Add the rstack skills

The framework uses two skills from [rstack](https://github.com/michaelshimeles/rstack). Install them with its own instructions
(they are not copied here; rstack's own skills have no open license):

```bash
npx skills add michaelshimeles/rstack -s unslop -s evidence-driven-testing
```

Or by hand: clone rstack and copy the `unslop` and `evidence-driven-testing` folders into `~/.claude/skills/`.

- `evidence-driven-testing` records a video of Claude testing each change. Needs Python 3 and FFmpeg.
  Check your machine with `python scripts/evidence.py doctor` from the skill folder. It records the whole screen, so close private windows first.
- `unslop` cleans AI phrasing out of anything a person will read.

rstack's other skills (`new-feature`, `greploop`) add git worktrees and Greptile PR reviews, for projects that live on GitHub.

## Then use it

1. Give Claude a goal and a reference: *"Study this site and write PLAN.md. Don't code yet."*
2. Fill in the "What I need from you" list in `PLAN.md`, then say go.
3. Ask for one change at a time. A screenshot and one sentence is enough.
4. Review each change. Keep it, tweak it, or change direction.
5. When it's ready: *"Do the privacy pass, then build for production."*

## Tools I use with it

Claude Code (in the Claude desktop app) · rstack skills (unslop, evidence-driven-testing) · React · Vite · TypeScript · Tailwind CSS · shadcn/ui · Framer Motion · FFmpeg · Python (Pillow)

The framework itself doesn't depend on that stack. `CLAUDE.md` works for any project Claude Code can build.

## License

MIT. Use it, change it, share it.
