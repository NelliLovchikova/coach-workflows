# Engineering Manager Workflow Automation

## About
This project automates Nelli's day-to-day Engineering Manager workflows using a
collection of specialised agents. Agents connect to Gmail, Google Calendar, Slack,
Jira, and Obsidian to reduce manual work across the full EM rhythm — from daily
briefings to sprint reviews, 1:1 prep, retros, and end-of-day wrap-ups.

## Available agents

| Trigger | Agent | What it does |
|---|---|---|
| `run morning briefing` | `morning-briefing` | Runs calendar-prep then comms-review in sequence |
| `prepare calendar` / `prep my day` | `calendar-prep` | Creates daily note, fetches calendar, creates meeting files |
| `check emails` / `slack review` / `comms review` | `comms-review` | Reads Gmail + Slack, writes Morning Briefing to daily note, sends Slack DM summary |
| `day wrap-up` / `end of day` | `day-wrapup` | Processes Zoom assets, reads meetings/email/Slack/Jira, writes Day Wrap-Up to daily note |
| `process zoom emails` / `zoom meeting assets` | `zoom-assets` | Finds Zoom "Meeting assets for" emails and copies summaries/actions to meeting files |
| `prep for 1:1 with [name]` | `1on1-prep` | Analyses past 1:1 notes, open actions, goals, Jira activity; flags career conversation if due |
| `run sprint review` / `prepare sprint review` | `sprint-review` | Pulls CLEN + partner team (CFO, CLAC) sprint data from Jira; writes structured review to Obsidian |
| `check team health` | `team-health` | Daily Jira health check for CLEN — sprint progress, blocked/stale tickets, per-person view |
| `prep retro` / `prepare retrospective` | `retro-prep` | Analyses last 14 days of Jira + 1:1 notes; surfaces themes and suggests retro agenda |

## Who is Nelli
- Engineering Manager (Coach) at Canva, Perth WA (AWST = UTC+8)
- Team: Cloud Enablement
- Obsidian vault path - don't load the whole vault: /Users/nelli/Documents/Obsidian/Canva

## Important — vault access
Always use the Obsidian CLI for all vault operations. Never use direct filesystem
commands (cat, find, ls, echo, tee) on the vault path. The vault has thousands of
files and filesystem access is both slow and unsafe.

## Obsidian vault structure
- Daily notes: `Daily/YYYY-MM-DD.md`
- Meeting files: `meeting/YYYY-MM-DD HHmm Meeting Title.md`
- People: `people/Full Name.md`
- Template for daily note: `template/daily.md`

Daily note format for meetings:
```
- 09:00 - 09:30 [[YYYY-MM-DD HHmm Meeting Title]]
```

## People references
Whenever a person is mentioned in any Obsidian content (daily notes, meeting files, wrap-ups),
always use a wikilink: `[[Full Name]]` — e.g. `[[Nelli Lovchikova]]`, `[[Rina Liu]]`.
Never write names as plain text. Obsidian resolves links automatically — do not prefix with `people/`.

Morning Briefing is appended under `## Morning Briefing` in the Notes section.
Day Wrap-Up is appended under `## Day Wrap-Up` in the Notes section.

## Obsidian CLI
Obsidian CLI must be enabled in Obsidian: Settings → General → Command line interface.
Use the `obsidian` command for all vault reads and writes.

Always pass `vault=Canva` to every obsidian command — Nelli has multiple vaults.

Key commands:
```bash
obsidian vault=Canva daily:path                              # get today's daily note path (returns Daily/YYYY-MM-DD.md)
obsidian vault=Canva daily:read                              # read today's daily note
obsidian vault=Canva daily:append content="text here"        # append to today's daily note
obsidian vault=Canva read path="Daily/YYYY-MM-DD.md"         # read any file by path
obsidian vault=Canva append path="Daily/YYYY-MM-DD.md" content="text"  # append to any file
obsidian vault=Canva create path="meeting/YYYY-MM-DD HHmm Title.md" content="text"  # create file
obsidian vault=Canva create path="Daily/YYYY-MM-DD.md" content="text"  # create daily note (no template folder configured)
```

Use `\n` for newlines in content values.

## MCP connections available
- Gmail (via Claude.ai connector)
- Google Calendar (via Claude.ai connector)
- Slack (via Claude.ai connector)

These are inherited automatically from your Claude.ai account when you run Claude Code
while logged in.

## Key Slack channels to monitor
- Team: #cloud-enablement-and-finops-teams, #cloud-enablement-bosses, #cloud-enablement-gcp-bosses, #cloud-enablement-team-on-call, #engineering-governance-leadership, #engineering-governance-subgroup, #trac-x-cloud-enablement, #core-infra-incoming-alrs
- Leadership: #coach-announcements, #infra-coaches, #tech-all-coaches
- Infra: #infra-announce
- Company wide: #technology, #team, #team-remote-anz
- Incidents: #canvadown

## Cloud Enablement team context

For detailed team context (scope, members, current projects, stakeholders, key links),
read the team note from the vault:

```bash
obsidian vault=Canva read path="Cloud Enablement Team.md"
```

This note contains:
- Team mission and scope (cloud account management, security/compliance, metadata)
- Current team members and who to contact for what
- Active projects and roadmap 
- Confluence team page: https://canvadev.atlassian.net/wiki/spaces/CoIn/pages/4249256005/Cloud+Enablement+Team
- Risks, ALRs, and outstanding work
- reference links

Load this note whenever you need context about the team's work, people, or priorities.

## Timezone
Always use AWST (UTC+8) / Australia/Perth for all times.

## Updating commands

When Nelli tells you to update a command, follow this process:

1. Identify which command is relevant to the current context
2. Understand what's changing:
   - The current command says to do this
   - Nelli told me to do this instead
   - So I should update the command to say this
3. Share those three statements with Nelli and ask for confirmation
4. After confirmation, update the relevant agent file in `.claude/agents/`