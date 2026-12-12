# My Clay preferences

Copy this file to `context/clay-preferences.md`, or let the `clay-cli` skill write it for you in Train mode. Your copy stays on your computer (it is in .gitignore).

## Workspaces
- Build workspace (new workflows go here): <name, id>
- Learned from: <workspace name: what was good there>
- Notes per workspace: `context/clay-training/<workspace name>.md`

| Workspace | Own API key connections |
|---|---|
| <name> | <e.g. ZenRows, LeadMagic> |

## Example tables
| Workspace | Table | Good or avoid | Why |
|---|---|---|---|
| <name> | <table> | good | <what to copy> |
| <name> | <table> | avoid | <e.g. waterfall too expensive> |

## Never do this
- <pattern from an avoid table, with the reason>

## Safety
- Never run more than 5 rows on a test without my OK.
- Show the credit cost before any run. Check the balance before and after.

## Naming
- Workflows: <for example "Client #1: New in role">
- Steps: `Input N -> what`, `Step N -> verb + what`, `Check N -> ICP or not?`, `Output N -> what`
- Audiences and segments: <pattern>

## AI provider
- Keys connected in Clay: <Claude / Gemini / GPT / none>
- Small jobs (clean, extract, format): <model>
- Judgment jobs (qualify, personalise): <model>

## Providers (cheapest first)
| Data point | Use | Own key or Clay credits | Why |
|---|---|---|---|
| Website scrape | <e.g. ZenRows> | own key | cheaper |
| Work email | <the finders you already have connected, cheapest first> | | stop at first valid |
| Email validation | <your validator> | | validate every found email |
| Google search | <e.g. Serper over HTTP> | own key | cheap |
| Owner / CEO lookup | Claygent, then Exa if low confidence | Clay credits | |

## Reuse first
- Saved Claygents: <name: what it does>
- Functions: <name: what it does>

## My rules
- <for example: stop at the first verified email>

## Prompts that worked
- <the prompt, and what it built>
