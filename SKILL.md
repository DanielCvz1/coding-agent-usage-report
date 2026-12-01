---
name: coding-agent-usage-report
description: Generate a privacy-safe, offline report of how you use coding agents (Claude Code, Codex, Cursor, Gemini CLI, Antigravity, Hermes, Pi, OpenClaw, OpenCode, Kimi, GLM, Windsurf, Cline, Amp, plus any you name) and send it to the Kylon hiring team with your application.
---

# Coding Agent Usage Report

Builds one HTML report from the local logs of the coding agents on this computer: active days,
prompts, agent steps, API-equivalent cost, models used and task complexity. The user reviews it
and emails it to the Kylon hiring team themselves.

## Privacy
- `scripts/scan_usage.py` uses only the Python 3 standard library (3.9+) and makes no network requests.
- It writes counts, dates, model names and tool categories only. It never writes prompts, responses,
  code, file paths, project or repository names, skill / MCP / plugin names, usernames, hostnames or emails.
- Nothing is sent automatically. The user opens the report, checks it, and sends it themselves.

## Steps
1. Ask the user whether they use coding agents that are not in the list above (for example Aider, Trae,
   Devin, Kiro, Zed). Pass them with `--other-agents "Name1,Name2"`; the report marks them as self-reported.
2. Run the script from this skill's folder. Do not read or summarize the logs yourself, and do not change its output:
   ```bash
   python3 scripts/scan_usage.py --out-dir ./coding-agent-report [--other-agents "..."]
   ```
3. Open `coding-agent-report/coding-agent-report.html` in the browser and ask the user to look it over.
4. Tell the user to send the report from the same Gmail or Outlook address they applied with:
   - If Kylon emailed them asking for this report, reply to that email and attach `coding-agent-report.html`.
   - Otherwise, use the Gmail or Outlook link the script printed. It opens a new email to `hr@kylon.io`
     with the subject and a short summary filled in; they attach `coding-agent-report.html`, add their
     name and the role, and press Send themselves.
