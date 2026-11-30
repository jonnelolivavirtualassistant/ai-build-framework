# My AI Build Framework

How I use and build with AI. The AI does the typing and the busywork.
I do the thinking and make the calls. You stay in charge. The AI does the heavy lifting.

Credits: [Shimeles](https://github.com/michaelshimeles) (rstack) and [Kenneth Villar](https://portfolio.brewedops.cloud/).

## Three stages, explained like you're five

**01 Get ready once** (one time per computer, then once per project)
1. AI: **Put the toolbox in.** One line to type, in the AI app you already use.
2. You: **Write your house rules.** Who you are, what you like, what it must never do.
3. AI: **Start the project.** It sets up the tools, the checks and the rules.

**02 Build one small piece** (again and again)
1. You: **Pick one small piece.** Small enough to check in one go.
2. AI: **Read the real instructions.** `opensrc`: it reads the real code, no guessing.
3. AI: **Write the test first.** TDD red: a test that fails, because the thing is not built yet.
4. AI: **Build until the test passes.** TDD green: you steer it back if it wanders off.
5. AI: **Tidy up.** `code-structure`: one of each thing, no messy copies.
6. Auto: **Safety scan.** `scanloop`: looks for leaked passwords, risky code and bad parts.
7. AI: **Check, fix, check again.** `greploop`: keeps going until nothing serious is left.
8. Auto: **Save it, robot checks it.** CI must pass. That means "done". It does not mean "live".

**03 Ship it** (only when you say so)
1. You: **Say "go live".** For this piece, every single time.
2. Auto: **Pre-flight check.** Everything saved, all checks green, a list of what goes live.
3. AI: **Make a backup, then upload.** The undo button is ready before anything changes.
4. AI: **Prove it is live.** Use it for real, or undo first and look later.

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

## Install the tools

None of these are copied into this repo. Install each from its own project:

| Tool | Used in | Install |
|---|---|---|
| [opensrc](https://github.com/vercel-labs/opensrc) (Vercel Labs, Apache-2.0) | Read the real code | `npm install -g opensrc` |
| rstack skills: `code-structure`, `greploop`, `evidence-driven-testing`, `unslop` ([our fork](https://github.com/jonnelolivavirtualassistant/rstack) of [Shimeles' rstack](https://github.com/michaelshimeles/rstack)) | Tidy, review loop, proof video, plain words | `npx skills add jonnelolivavirtualassistant/rstack` |
| `scanloop` from [agentic-framework-kit](https://github.com/brewed-ops/agentic-framework-kit) (MIT) | Safety scan | follow that repo's README |
| [Greptile](https://www.greptile.com) on your GitHub repo, plus a signed-in `gh` | Needed by `greploop` | install the Greptile GitHub app |
| A CI workflow (for example GitHub Actions) | Robot check on every save | add one that runs your tests and build |

Notes:
- `evidence-driven-testing` needs Python 3 and FFmpeg. Run `python scripts/evidence.py doctor` from the skill folder. It records the whole screen, so close private windows.
- rstack is kept as a GitHub fork so credit and history stay with its author. Its own skills have no open license, so they are not copied into this repo.

## Then use it

1. Give Claude a goal and a reference: *"Study this site and write PLAN.md. Don't code yet."*
2. Fill in the "What I need from you" list in `PLAN.md`, then say go.
3. Pick one small piece at a time. A screenshot and one sentence is enough. Claude runs the 8 build steps.
4. Review each piece. Keep it, tweak it, or change direction.
5. When it's ready, say *"deploy"*. Claude runs the preflight, backs up, uploads and proves it is live.

## Tools I use with it

Claude Code (in the Claude desktop app) · opensrc · rstack skills · scanloop · Git, GitHub and CI · Greptile · React · Vite · TypeScript · Tailwind CSS · shadcn/ui · Framer Motion · FFmpeg · Python (Pillow)

The framework itself doesn't depend on that stack. `CLAUDE.md` works for any project Claude Code can build.

## License

MIT. Use it, change it, share it.
