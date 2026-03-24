# Claude Diary — Auto-Logging Work Sessions

## Goal
A system where Claude automatically logs everything I'm working on throughout the day, across machines (office laptop + home desktop). Produces both raw logs (for Claude to reference mid-day) and polished diary entries (for me to read).

## Architecture (agreed so far)

### 1. Stop Hook (fires after every Claude session)
- Configured in **global** Claude Code settings (so it works on both machines)
- Calls the Claude API with the assistant's last message + working directory context
- Appends a structured entry to a daily raw log file:
  - Timestamp
  - Project / working directory
  - Summary of what was done
  - Key decisions made
  - Files touched
  - **Session context snapshot** — a dense paragraph so a future Claude session could "resume" (what was in progress, blockers, next steps)

### 2. Scheduled Trigger (end of day)
- Reads all of today's raw log entries
- Produces a polished narrative diary entry: themes, progress across projects, open threads

### 3. In-Session Usage
- At session start, Claude can read today's raw log for context
- "Pick up where I left off on X" → Claude reads the session snapshot and gets oriented

## Open Decisions
- [ ] **Storage location for diary files** — needs to be accessible from both machines. Options:
  - Git repo (this repo?) pushed to GitHub/remote
  - OneDrive / cloud-synced folder
  - Both (git repo in a synced folder)
- [ ] **Claude API key setup** — the hook script needs an API key to call Claude for summarisation. Check if one is already configured or needs setting up.
- [ ] **Scheduled trigger timing** — end of workday? Midnight? Multiple times per day?
- [ ] **Hook script language** — bash script? Python? (needs to work on both machines)
- [ ] **Diary file format** — markdown? One file per day? One big file with date headers?

## Next Steps
1. Resolve open decisions above
2. Write the hook script (calls Claude API, appends to daily log)
3. Configure the Stop hook in global Claude Code settings
4. Set up the scheduled trigger for polished diary generation
5. Test end-to-end on one machine
6. Clone/sync to second machine
7. Optionally: add a start-of-session hook or prompt that auto-loads today's log for context
