# Ireland Total Overhaul
Idle as of 2027-01-01. HOI4 players steer Ireland through constitutional change, neutrality and Northern Ireland via focuses, events and custom interfaces.
See README.md for installation and status, docs/ireland_systems.md for design and docs/ireland_event_programme.md for event plans.
Enable the mod in the launcher and start as Ireland in 1936. Check a changed focus through its event, tooltip and saved outcome after reload. Inspect error.log for script and localisation errors.
Use the HOI4 skills in .agents/skills or .claude/skills and specialist roles in .codex/agents or .claude/agents. README.md covers MCP setup.
Keep localisation in UTF-8 with BOM and constants in the file that uses them. Prefer country-specific daily hooks.
8. `on_weekly`, `on_daily`, `on_monthly` and similar on actions iterate over all countries by default unless a narrower scope is explicitly required. `on_daily_TAG` are allowed.
   - Only use these types of on actions (which iterate through every country by default) when the user explicitly asks for it.
   - If you believe a whole world iteration is required, stop and ask for permission. Do not implement it until permission is granted.
17. Design fallbacks and reductions of requested functionality require user approval unless already authorized. Direct source and reference review and local checks are preauthorized verification alternatives and do not require another permission question. A wired sourced portrait remains an explicitly pending source placeholder until the user supplies its HOI4-style replacement.
For a Workshop update, verify descriptor.mod against the existing item and upload the tested mod through the launcher.
Merge pull requests and push without asking the maintainer once the required checks pass (maintainer decision D-23, 2026-11-06). Never force push, never reset or clean in a way that loses work, and never delete a branch with unmerged work.
