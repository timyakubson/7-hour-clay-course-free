---
name: clay-cli
description: >
  Use Clay through the Clay CLI: train it on how the student builds, build
  workflows from a dictated prompt, keep data in Audiences instead of tables,
  and turn proven Claygents into reusable functions. Use when the student says
  "train the CLI", "learn how I build", "build a workflow", "find [people] at
  [companies]", "move my tables to audiences", "is this already in my
  audiences", "improve this Claygent", "make this a function", or "check my
  Clay costs". For first-time install and sign-in, use `connect-clay` first.
---

# Clay CLI

Audiences are where data comes from. Workflows are the default build surface, not tables. The CLI is how a student builds both by describing what they want.

Built from Eric Nowoslawski's advice (Clay, Dec 2026) and Tim Yakubson's cohort sessions. Clay ships changes weekly, so this skill describes the method and hands exact command syntax to Clay's own plugin skills and `clay <command> --help`.

## Tables vs workflows: the actual rule

A brand new student can choose either path for their very first build:

- **Build a table first** (`clay-table-planner`), if they want to see Clay logically, cell by cell, before handing the work to an agent. A table also stays the right surface for Clay certification prep (graded on tables).
- **Go straight to workflows** with this skill, if they would rather learn by describing the job and watching it get built.

Either is fine for a first build. The point of a table first is to make the student think about Clay's logic (inputs, enrichments, qualification, output) before automating it, not to avoid automation altogether. **Past that first build, every new build is a workflow.** No new tables once the student has built at least one thing and understands the shape of a build.

## Rules (every mode)

1. **5 rows max on any test.** Never run more than 5 rows without the user typing OK. This is the Clay-wide standard across this repo (table or workflow).
2. **Cost before credits.** Before any run, say the expected credit cost per row and in total. Run `clay credits balance` before and after every run and report the difference.
3. **Right workspace.** Before building anything, run `clay workspaces current` and say which workspace you are in. Never build in a client's or employer's workspace unless the user names it. `clay workspaces switch` changes the workspace for every later command, so after any switch, switch back to the build workspace and confirm it.
4. **No new tables past the first build.** Every new build after that is a workflow. Exceptions: a student building their very first Clay thing (see "Tables vs workflows" above), or Clay certification prep.
5. **Read the preferences file first.** If `context/clay-preferences.md` exists, follow it. If something is built differently from the user's way, ask "Add that to your preferences file?" and write it there when they say yes.
6. **Fix the prompt, not the output.** If a test result is wrong, change the prompt or the preferences file, then rerun the 5 rows. Never hand-edit results to make a test pass.
7. **Exact syntax comes from Clay.** For command details use Clay's own plugin skills (`clay:workflows`, `clay:audiences`, `clay:cli`, `clay:signals`, `clay:schedules`) and `clay <group> <cmd> --help`. If a command here fails, check the help text before guessing.
8. **Never print tokens or API keys.** Sign-in happens in the browser, see `connect-clay`.
9. No em dashes or en dashes in anything you write.

## Pick the mode

| The user says | Mode |
|---|---|
| train the CLI, learn how I build, check my costs | 1. Train |
| build / find / enrich / any dictated job | 2. Build |
| audiences, move my tables, "already in my audiences?" | 3. Audiences |
| improve a Claygent, make a function, reuse this | 4. Improve |

If `context/clay-preferences.md` does not exist and the user asks to build, offer Train first (one time, 20 to 30 minutes). If they are brand new to Clay, skip straight to the Rules above and let them pick table or workflow for the first build.

## 1. Train (Eric's method)

1. **Choose the workspaces to learn from.** Most people have built tables in more than one workspace (their own, an agency's, clients'). Learning from all of them gives a better picture of how they build.
   - Run `clay workspaces list` and show what they are signed into.
   - Ask: "Which other workspaces have you built good tables in?" and "Which one workspace should new workflows be built in?" (the build workspace).
   - To add missing ones, the user runs `clay login` again and ticks every workspace they want on the consent screen (up to 10 per sign in, run it again for more; signing in keeps the ones they already have). With `clay login --device` it is one workspace per run. They can only add workspaces they are a member of. For a client workspace they have left, they ask the client to invite them back, or skip it.
   - Confirm the final list with `clay workspaces list`.
2. **Study each workspace, one at a time, read only.** For each workspace on the list:
   - `clay workspaces switch <id>`, then `clay workspaces current` to confirm.
   - Review with read commands only: `clay tables list` and `clay workbooks list` (both page with `--limit 100` and `--cursor`; in shared workspaces add `--filter owner.id=<their user id from clay whoami>` to see only their own tables), `clay functions list`, `clay claygents list`, `clay routines list`. Never create, run or change anything in a workspace you are studying.
   - To study a table in depth, use `clay tables columns get <tableId>`: it returns every column with its provider, inputs, run condition and prompt. (`columns list` only gives names.)
   - **Free workspaces cannot be read.** Table reads need a paid or trial plan (`auth_forbidden` otherwise). Workaround: open the workbook's share link, click "Create workbook using template" and copy it into a paid or trial workspace the user can read, then study the copy there. A share link opened without signing in only shows table names, column counts and credit estimates, not the columns.
   - **Confirm the examples with the user before studying anything.** Show a numbered shortlist of their tables (name, workbook, created date; up to 20 at a time, newest first, tests and copies left out) and ask them to mark each one:
     - **Good:** "this is how I like to build"
     - **Avoid:** "built, but I do not like how" (ask for one line on why: too many columns, wrong provider, messy naming, too expensive, poor results)
     - **Skip:** not relevant (old, test, someone else's style)
     They can answer in one line, for example "good: 1, 4, 7. avoid: 2 (waterfall too expensive), 9. skip the rest". Only study tables marked good or avoid. If nothing is marked good in a workspace, ask whether to skip that workspace.
   - Study the **good** tables for patterns to copy, and the **avoid** tables for patterns never to repeat, using the user's reason as the rule.
   - Write notes to `context/clay-training/<workspace name>.md`: the tables marked good and avoid (with the reasons), naming, structure, enrichments and providers, connections with their own API keys, Claygents and functions worth reusing.
3. **Merge into one preferences file.** Write `context/clay-preferences.md` from `references/clay-preferences.example.md`:
   - patterns that repeat across the good tables become the rules, with the table names listed as examples
   - patterns from the avoid tables go under "Never do this", each with the user's reason
   - if a pattern shows up in both good and avoid tables, ask which way they want it
   - where workspaces disagree (for example two naming styles), show both and ask which wins
   - connections and API keys belong to one workspace and do not carry over, so list them per workspace and mark which ones the build workspace still needs
   - client specific details (their ICP, their messaging) stay in that workspace's notes, not in the general rules
   - the 5 row rule and the cost rule
   Show the file before saving it. Ask: "Anything wrong or missing?"
4. **Switch back** to the build workspace and confirm with `clay workspaces current`.
5. **Carry over what exists.** In each workspace you studied, and in the build workspace, list saved Claygents (`clay claygents list`), functions and routines (`clay functions list`, `clay routines list`). Record them in the preferences file under "Reuse first" so you reuse them instead of rebuilding. Saved Claygents and functions live in the workspace they were made in, so for ones found in another workspace, offer to recreate them in the build workspace (show the plan and cost first). Then look at the enrichments they use most and suggest templates and functions to create. Show the list, build nothing yet.
6. **Check costs** (Clay changes its data credit prices, so check the current ones). For every provider where they use their own key, ask which plan they are on with that vendor directly. Compare their cost per lookup with Clay's current data credit price. Write the cheaper option per provider into the preferences file. Never guess a vendor's price, ask the user or check the vendor's pricing page.
7. **Add their rules.** Offer these examples and write the ones they want:
   - "Scrape websites with my own ZenRows key, not Clay's scrape website action."
   - "Run Claygent first. Keep the answer if confidence is medium or higher. If low or not found, send it to Exa as a backup."
   - "Find emails cheapest first with the finders I already have connected. Stop at the first verified email."
   - "My AI provider is Claude / Gemini / GPT" (whichever keys they have connected in Clay), so every AI step uses it. See `references/model-choice.md`.
   - A naming pattern, for example `Client - ICP - date`.

## 2. Build (a workflow from one prompt)

1. Take the whole job in one prompt, ideally dictated. Example: "Find chief marketing officers at banks with 50 to 200 employees. Find their work emails. Use Claygent to find the last time their company sponsored an event."
2. **Plan with Input, Action, Output before building** (the same I-C-O logic as `clay-table-planner`, just aimed at a workflow instead of a table):
   - **Input:** where the data starts. Check Audiences first (mode 3). Otherwise a Clay search (`clay searches query-mode reference` for the grammar), a CSV (a CSV upload trigger on the workflow), the CRM or a webhook.
   - **Start from a proven pattern** if one fits: `references/template-patterns.md` (local businesses, competitor or tool followers, job post keywords, new in role, job posts, lookalikes, mobile numbers).
   - **If the job ends in an email or message, work backwards from the copy.** List every `{variable}` in the copy, and for each one: where it comes from, the step number, and the prompt if it needs AI. Show this table. The steps in it are the workflow.
   - **Action:** what Clay does, step by step as a person would do it by hand: enrich (add a data point), qualify (decide if it fits), personalize (write something specific). Reuse anything listed under "Reuse first". Qualify before you pay: cheap checks first, and every paid step gets a run condition on the step before it. Cheapest provider first, one provider per data point unless the user agreed to a waterfall. Pick each AI step's model with `references/model-choice.md`.
   - **Output:** the audience the results go back to, plus any destination (sequencer, CRM, LinkedIn tool).
   - **Cost:** credits per row and for the full list.
   Show the plan. Wait for OK.
3. Build it as a workflow, following `clay:workflows`.
   - **Name every step so a newcomer can follow it:** `Input N -> what`, `Step N -> verb + what`, `Check N -> ICP or not?`, `Output N -> what`. Put instructions for the next person in the name, for example `(change job titles here)`.
   - **Email waterfall:** use the email finders and validators the user **already has connected** (their keys, listed in the preferences file), cheapest first. Check what exists with the workspace's connections before adding any. Validate every found email and stop at the first valid one. If none are found, fall back to the cheapest proven Claygent (Improve mode), then validate its answer too. A final "master email" step takes the first valid email in waterfall order.
   - **Clean names before they reach copy with `data-normalization`** (full name, first name, company name). Run it only on rows that already passed qualification and have a valid email, so credits are never spent cleaning a name the workflow will discard. Fallback first name when nothing resolves: "there" ("Hi there").
   - **Personalised first lines:** pick from `references/first-liners.md`, preferring data the workflow already has.
4. **Before any data goes in:** check that auto run is off, or that every paid step is gated. Never let an import trigger a full run.
5. Run 5 rows. Show every column for those rows and ask the user to check them by hand: right people? real emails? is the Claygent answer sourced? Test each filter on one row that should pass and one that should fail.
6. If anything is wrong, change the prompt or preferences (Rule 6) and rerun 5 rows. When 5 rows are right, run 10 rows (with the user's OK) and check again.
7. Full run only after the user says OK. Report credits before and after.
8. Read back what Clay saved for a few rows (`clay workflows runs`, `clay workflows analysis`) and show them.
9. Save results to Audiences with the write to Audiences step (`upsert-audiences-record`), keyed on email or LinkedIn URL for people and domain for companies, the lookup keys that stop duplicates. Ask first if the records are new (from a CSV or a search). For an `audience_enrichment` workflow, `clay workflows ensure-audience-writeback <workflowId>` adds that step and you then configure its fields. See `references/audiences.md`.
10. Offer to save the prompt that worked to the preferences file under "Prompts that worked".

## 3. Audiences (your mini database in Clay)

Read `references/audiences.md` first, it has the full detail (fields and duplicate-prevention keys, what the CLI can and cannot do, four ways to get records in, checking coverage before trusting a filter, and the common mistakes). Short version below.

Audiences stores every person and company once (deals too, read only). An **audience** (also called a segment) is a saved, live filter over people or over companies, nothing is copied into it, records move in and out as their data changes. The CLI reads, counts and organises; records are written only by the "write to Audiences" step (`upsert-audiences-record`) inside a workflow, never directly.

1. Audiences come in two types: **people** and **companies**. Never put companies in a people audience, and the type cannot change once an audience is made.
2. **Before paying for data**, ask the database first: `clay audiences records search-count --query 'count from people where ...'` (free). Check the field you plan to filter on is actually filled (`is_not_null`) before trusting a filter on it, a filter on a mostly empty field quietly returns nothing and that nothing means nothing. Only enrich or search for what is missing.
3. **Get records in, four ways:** a CSV (a workflow with a CSV upload trigger, ending in the write step), new people or companies from a Clay search (an upsert workflow wrapped in a routine, `clay routines create workflow`, run over the results), the CRM (connected in the Clay app, syncs automatically), or an old table with recent data (`clay tables list`, `clay tables rows`). **Move up-to-date tables in, but never assume all of them.** Show candidate tables with recent data as a numbered list and ask explicitly: "Which of these do you want moved into an audience, if any?" Never build the write back for a table the user did not pick, and accept "none of these" as a valid answer. For each table they do pick, build a workflow that reads those rows and ends with the write step. Always write people with an email or LinkedIn URL and companies with a clean domain, those are the lookup keys that stop duplicates, and store where each record came from in a "List source" field.
4. **Segments** are lists within the list, filters set because the message changes (CMOs vs directors of paid media, banks vs credit unions). Also worth building: a work queue segment (for example "People with no email", point an enrichment workflow at it and it empties itself as emails get found) and a do not contact segment (clients, Germany, Canada, past replies, checked before any send). Name every segment so a newcomer knows what is in it (`People | No email | enrichment queue`, not "New People segment"), and archive test ones. The four default segments (TAM companies, TAM contacts, ABM tier 1 companies, ABM tier 1 contacts) only apply if the student works for one company and uses Audiences as their database.
5. **Enrich a segment:** a workflow triggered by the segment (`audience_segment` trigger), enrichment steps, then the write step back onto the same records. For an `audience_enrichment` workflow, `clay workflows ensure-audience-writeback <workflowId>` adds that step. Test with `clay workflows runs test <workflowId> --audience-segment <segmentId> --limit 5`.
6. Keep audiences fresh with signals (`clay signals`) for job changes, new hires, funding and job posts, or a recurring agent schedule (`clay schedules`). Show the cost before turning anything on.

## 4. Improve and reuse

1. **Write Claygent prompts with the pattern in `references/claygent-prompts.md`** (input, one task, exact output).
2. **Improve a Claygent before scaling it (Eric's bake off).** The user hand checks 20 to 50 rows so the right answers are known. Then run as many Claygent variants on those same rows as it takes: tighter prompt, fewer web steps, a smaller model, a different provider's model, and a non Claygent option (a plain AI step, or Exa). Report accuracy and cost per row for every variant, and keep going until accuracy stops going up. **The winner is the cheapest variant that hits the accuracy target, not the most accurate one.** Eric took a "find the owner of this local business" Claygent from about 50% to 88% correct on 1,000 rows this way, at about 0.1p per row, against Exa at 92% for about 0.5p. So he runs Claygent first, keeps answers with medium confidence or higher, and sends only low confidence or not found rows to Exa.
3. **Save the winner** as a saved Claygent (template) and as a function, so every workflow reuses it. Add it to "Reuse first" in the preferences file.
4. **Turn other repeated steps into functions:** the email waterfall, company name to domain, and every HTTP API call they use often (one function per API so the rate limit is shared).

## Troubleshooting

- A run stopped with a credit limit error while the workspace has credits: a per-user credit limit is set. Only a workspace admin can change it.
- A command fails: `clay <group> <cmd> --help`, then `clay support` for the support link. Report bugs with `clay feedback`.
- The build looks nothing like the user's style: the preferences file is missing or stale, rerun Train.

## Related skills

- `connect-clay` for first-time install and sign-in.
- `clay-table-planner` for a student's optional first build (learning Clay's logic in a table) or Clay certification prep. Not the default path past that.
- `data-normalization` for cleaning names and company names before they reach copy.
- `contact-data` for the approval gate and verification rules on emails and phones, which this skill's email waterfall step still has to respect.
