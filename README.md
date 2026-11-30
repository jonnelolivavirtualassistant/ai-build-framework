# AI Build Framework

The loop I use to build websites and tools with **Claude Code**: I make every call, Claude does the heavy lifting,
and every change gets checked on the real page before the next one starts.

My own portfolio was built this way.

## Three stages

| Stage | When | Who does what |
|---|---|---|
| **01 Plan it** | once per project | **Me:** bring the goal and a reference. **Claude:** study it and write `PLAN.md`. **Me:** fill in content and approve. |
| **02 Build one small change** | repeats for every change | **Me:** ask for one change (a screenshot and a short note). **Claude:** read the code, make the change. **Auto:** typecheck and build. **Claude:** check the real page on desktop, phone, light and dark. **Me:** review. |
| **03 Ship it** | only when I say so | **Claude:** privacy pass on screenshots and videos. **Me:** give the go-ahead. **Auto:** production build. |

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

## Then use it

1. Give Claude a goal and a reference: *"Study this site and write PLAN.md. Don't code yet."*
2. Fill in the "What I need from you" list in `PLAN.md`, then say go.
3. Ask for one change at a time. A screenshot and one sentence is enough.
4. Review each change. Keep it, tweak it, or change direction.
5. When it's ready: *"Do the privacy pass, then build for production."*

## Tools I use with it

Claude Code (in the Claude desktop app) · React · Vite · TypeScript · Tailwind CSS · shadcn/ui · Framer Motion · FFmpeg · Python (Pillow)

The framework itself doesn't depend on that stack. `CLAUDE.md` works for any project Claude Code can build.

## License

MIT. Use it, change it, share it.
