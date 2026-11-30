# AI Build Framework

How I build websites, tools and automations for clients with **Claude Code**, explained simply:
the client is the boss, the AI is the helper, and everything gets proven.

Based on [rstack](https://github.com/michaelshimeles/rstack) by Michael Shimeles. Layout inspired by [Kenneth Villar](https://portfolio.brewedops.cloud/).

## Four steps for every job

| Step | Like you're five | Tool |
|---|---|---|
| **01 Make a safe copy** | Draw on tracing paper, so the real drawing never gets ruined. | `new-feature` |
| **02 Build it neatly** | Look before touching, build it, keep one tidy toy box. | `code-structure` |
| **03 Prove it works** | Show your homework: a video of the test working. | `evidence-driven-testing` |
| **04 Hand it over** | Plain words, before and after pictures, and a teacher who marks it until it gets full marks. Then the client says yes. | `unslop`, `before-and-after`, `greploop` |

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

The four steps use skills from [rstack](https://github.com/michaelshimeles/rstack). Install them from rstack itself
(they are not copied here; rstack's own skills have no open license):

```bash
npx skills add michaelshimeles/rstack
```

What each one needs:
- `new-feature`: a git repo with a `main` branch.
- `code-structure`: nothing extra.
- `evidence-driven-testing`: Python 3 and FFmpeg. Run `python scripts/evidence.py doctor` from the skill folder. It records the whole screen, so close private windows.
- `before-and-after`: `npm i -g @vercel/before-and-after agent-browser`. Its default upload host is public; use `--upload-url` for anything private.
- `greploop`: the [Greptile](https://www.greptile.com) app on your GitHub repo and a signed-in `gh`.
- `unslop`: nothing extra.

## Then use it

1. Give Claude a goal and a reference: *"Study this site and write PLAN.md. Don't code yet."*
2. Fill in the "What I need from you" list in `PLAN.md`, then say go.
3. Ask for one change at a time. A screenshot and one sentence is enough.
4. Review each change. Keep it, tweak it, or change direction.
5. When it's ready: *"Do the privacy pass, then build for production."*

## Tools I use with it

Claude Code (in the Claude desktop app) · rstack skills · Git and GitHub · Greptile · React · Vite · TypeScript · Tailwind CSS · shadcn/ui · Framer Motion · FFmpeg · Python (Pillow)

The framework itself doesn't depend on that stack. `CLAUDE.md` works for any project Claude Code can build.

## License

MIT. Use it, change it, share it.
