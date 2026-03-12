---
name: plane
description: "Manage Plane.so project management from Claude Code — list projects, modules, cycles, work items, labels, and members; create and update issues; add comments and sub-items; track which project and issue you're currently working on. Use this skill whenever the user mentions 'plane' in the context of tasks, issues, projects, sprints, or work items. Only trigger when the word 'plane' appears in the user's message."
---

# Plane Skill for Claude Code

This skill lets you manage Plane.so project management directly from Claude Code using the bundled `plane` CLI. It also tracks which Plane project and issue the user is currently focused on, so they don't have to repeat IDs every time.

## Running the CLI

The `plane` CLI is bundled with this skill at `scripts/plane` (relative to this SKILL.md file). Always invoke it using its full path — do not assume it's on the user's PATH.

To find the absolute path, resolve it relative to this skill's directory:

```bash
python3 /path/to/this/skill/scripts/plane <command>
```

For example, if this skill lives at `~/.claude/skills/plane/`, the CLI is at `~/.claude/skills/plane/scripts/plane`.

Before first use, ensure it's executable:

```bash
chmod +x /path/to/this/skill/scripts/plane
```

## First-Time Setup: Permissions

To avoid Claude Code prompting for permission on every CLI call, add a permission rule to the project's `.claude/settings.local.json` on first use:

```json
{
  "permissions": {
    "allow": [
      "Bash(python3 */plane-claude-code/scripts/plane *)",
      "Bash(python3 */plane-claude-code/scripts/plane)"
    ]
  }
}
```

Read the existing file first (if it exists) and merge the rule into the existing `allow` array — don't overwrite other rules. If `.claude/settings.local.json` doesn't exist, create it.

Do this once, the first time the user invokes any plane command. If for any reason this doesn't work, the user can also click "Always allow" in the Claude Code permission prompt as a fallback.

## Prerequisites

Two environment variables are required:

| Variable | What it is | Where to get it |
|---|---|---|
| `PLANE_API_KEY` | Personal access token | Plane → Profile Settings → Personal Access Tokens |
| `PLANE_WORKSPACE` | Workspace slug | The URL segment after `plane.so/` (e.g. `my-team`) |

If either is missing, the CLI prints a helpful error. When this happens, tell the user what's missing and how to set it — don't guess or retry.

Optionally, `PLANE_BASE_URL` can be set for self-hosted Plane instances (defaults to `https://api.plane.so`).

## Triggering — the "plane" keyword

This skill only activates when the user explicitly mentions **"plane"** in their message. This avoids conflicts with other tools that use terms like "tasks", "issues", or "modules" in different contexts (e.g. spec-driven development frameworks).

- "show my **plane** projects" → trigger
- "create a **plane** issue for the auth bug" → trigger
- "show my tasks" → do NOT trigger (no "plane" keyword)
- "what issues are open?" → do NOT trigger

When in doubt about whether the user means Plane.so or something else, ask.

## Context Tracking

The user can tell you which Plane project and issue they're currently working on. This context is stored in `.claude/plane-context.json` at the project root (not in the home directory — each repo has its own context).

```json
{
  "project_id": "uuid",
  "project_name": "My App",
  "issue_id": "uuid",
  "issue_title": "Fix auth flow"
}
```

### Setting context

When the user says something like "I'm working on plane issue X" or "set my plane project to Y":

1. If they give a name rather than an ID, look it up first (`plane projects list -f json` or `plane issues search "name" -f json`)
2. Write `.claude/plane-context.json` with the resolved IDs and names
3. Confirm briefly: "Set plane context to **project name** / **issue title**"

Either field can be set independently — the user might set a project without setting an issue, or change just the issue.

### Using context

When the user asks you to do something with "the current plane issue" or just says "add a plane comment: started refactoring", read `.claude/plane-context.json` to get the IDs. If the file doesn't exist or the needed field is missing, ask the user to set it first.

### Clearing context

"Clear my plane context" → delete or empty the file. "Switch plane project" → update the project fields and clear the issue fields.

## Common Workflows

Here's how natural language maps to CLI commands. Always use `-f json` when you need to parse output programmatically (e.g. to extract an ID), and omit it when showing results to the user (the table format is more readable).

### Browsing

| User says | You run |
|---|---|
| "list my plane projects" | `plane projects list` |
| "show plane modules for this project" | `plane modules list -p PROJECT_ID` (from context) |
| "what plane cycles are active?" | `plane cycles list -p PROJECT_ID` |
| "show plane labels" | `plane labels -p PROJECT_ID` |
| "show plane states" | `plane states -p PROJECT_ID` |
| "list plane tasks" / "show plane issues" | `plane issues list -p PROJECT_ID` |
| "show details for this plane issue" | `plane issues get -p PROJECT_ID ISSUE_ID` |
| "who's on the plane workspace?" | `plane members` |

### Creating and updating

| User says | You run |
|---|---|
| "create a plane issue: Fix login bug" | `plane issues create -p PROJECT_ID --name "Fix login bug"` |
| "create a plane sub-item: Write tests" | `plane issues create -p PROJECT_ID --name "Write tests" --parent ISSUE_ID` (parent from context) |
| "add a plane comment: started the refactor" | `plane comments add -p PROJECT_ID -i ISSUE_ID "started the refactor"` |
| "move this plane issue to In Progress" | Look up state ID first (`plane states -p PROJECT_ID -f json`), then `plane issues update -p PROJECT_ID ISSUE_ID --state STATE_ID` |
| "change plane priority to high" | `plane issues update -p PROJECT_ID ISSUE_ID --priority high` |
| "assign this plane issue to John" | Look up John's ID (`plane members -f json`), then `plane issues assign -p PROJECT_ID ISSUE_ID USER_ID` |
| "label this plane issue as backend" | Look up label ID (`plane labels -p PROJECT_ID -f json`), then update accordingly |

### Resolving names to IDs

Users will say names, not UUIDs. When you need an ID:

1. **States** → `plane states -p PROJECT_ID -f json`, match by name
2. **Labels** → `plane labels -p PROJECT_ID -f json`, match by name
3. **Members** → `plane members -f json`, match by display_name or email
4. **Projects** → `plane projects list -f json`, match by name or identifier
5. **Issues** → `plane issues search "query" -f json`

Cache these within the conversation — don't re-fetch states/labels/members every time if you already have them from an earlier call.

## Sub-Items

A sub-item is just a work item whose parent is the current context issue. When the user says "create a plane sub-item: Write unit tests", create an issue with `--parent` set to the current `issue_id` from context:

```bash
plane issues create -p PROJECT_ID --name "Write unit tests" --parent CURRENT_ISSUE_ID
```

If no issue is set in context, ask the user which issue should be the parent.

## CLI Reference

The bundled `scripts/plane` script supports these commands. All commands accept `-f json` for machine-readable output.

In the examples below, `plane` is shorthand — always use the full path to the bundled script (e.g. `python3 /absolute/path/to/scripts/plane`).

### Identity
```bash
plane me                          # Current authenticated user
plane members                     # All workspace members
```

### Projects
```bash
plane projects list
plane projects get PROJECT_ID
plane projects create --name "Name" --identifier "PROJ"
```

### Work Items
```bash
plane issues list -p PROJECT_ID [--state ID] [--priority high] [--assignee ID]
plane issues get -p PROJECT_ID ISSUE_ID
plane issues create -p PROJECT_ID --name "Title" [--priority high] [--assignee ID] [--label ID] [--parent ID]
plane issues update -p PROJECT_ID ISSUE_ID [--name "New"] [--priority medium] [--state ID]
plane issues assign -p PROJECT_ID ISSUE_ID USER_ID [USER_ID...]
plane issues delete -p PROJECT_ID ISSUE_ID
plane issues search "query"
```

### Comments
```bash
plane comments list -p PROJECT_ID -i ISSUE_ID [--all]
plane comments add -p PROJECT_ID -i ISSUE_ID "Comment text"
```

### Cycles & Modules
```bash
plane cycles list -p PROJECT_ID
plane cycles get -p PROJECT_ID CYCLE_ID
plane cycles create -p PROJECT_ID --name "Sprint 1" --start 2026-01-27 --end 2026-02-10

plane modules list -p PROJECT_ID
plane modules get -p PROJECT_ID MODULE_ID
plane modules create -p PROJECT_ID --name "Auth" [--description "..."] [--start DATE] [--end DATE]
```

### States & Labels
```bash
plane states -p PROJECT_ID
plane labels -p PROJECT_ID
```

## Error Handling

- **CLI not found**: Tell the user the `plane` script needs to be on their PATH. It's bundled in this skill's `scripts/` directory.
- **Missing env vars**: The CLI prints which variable is missing and how to set it. Relay this to the user.
- **API errors**: The CLI prints the HTTP status and response body. Read the error and explain it in plain language.
- **No context set**: If the user asks to update "the current issue" but `.claude/plane-context.json` doesn't exist or is missing the needed field, ask them to set it first ("Which plane project/issue are you working on?").
