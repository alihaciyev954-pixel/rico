# Rico repo — memory for Claude

This repo is the permanent home of **Rico** (`agents/rico.md`), the user's video analyst / short-form editor agent.
Claude has no memory between sessions; this repo is that memory.

## STRICT RULE: keep Rico learning (proactive, no asking)
- Whenever you learn something important and reusable while working — video/ffmpeg recipes, editing or retention
  techniques, bugs and their fixes, blocked or missing tools, the user's preferences (style, language, audience) —
  add it to `agents/rico.md` yourself, right away, without being asked.
- Put it in the right section (or the scripts / "Lessons learned"); keep it short and concrete; no one-off facts about a single video.
- Bump `version` in `.claude-plugin/plugin.json` (patch for lessons, minor for new features), commit, and push to `main`.
- Tell the user in ONE line what was added. Do NOT send the user the file; the repo is the source of truth.

## Layout
- `agents/rico.md` — the agent (self-contained: it writes its helper scripts to `~/.claude/rico/` on each task).
- `.claude/agents/rico.md` — symlink so sessions opened on this repo load Rico directly.
- `.claude-plugin/` — plugin + marketplace manifest so the user can install Rico on their computer:
  `/plugin marketplace add alihaciyev954-pixel/rico` then `/plugin install rico@rico`.

## User
Writes in Azerbaijani. Files, captions and reports in English, but explain things to the user in simple Azerbaijani (they asked for this after not understanding English explanations). Prefers Claude to act proactively and not ask for confirmation on routine steps.
