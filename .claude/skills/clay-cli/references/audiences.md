# Audiences, explained and used through the CLI

Checked against Clay CLI 1.4.0 and Clay's own `audiences` and `workflows` plugin skills (Dec 2026). For exact flags, run `clay audiences <cmd> --help`.

## 0. Why bother: the top 5 use cases

1. **Look up before you pay.** Check what is already stored (and already has an email) before any search or enrichment. Only buy what is missing.
2. **Write back after every workflow.** End every build with the write to Audiences step, so everything you paid for lands in one place and the database grows with every campaign.
3. **Work queues that empty themselves.** An audience like "People with no email" plus an enrichment workflow triggered by it. Filled records drop out, new ones drop in.
4. **Signals on your own list.** Job change, new hire, funding and job post signals on records you already have, firing a workflow when something happens.
5. **One do not contact source.** Clients, partners, past replies, banned countries and people already in a live campaign as audiences, checked before every send.

Also: re-engage closed lost deals on a new signal, and push personal emails to ad platforms for better match rates.

## 1. The three words

| Word | What it is |
|---|---|
| **Audiences** (the product) | Your own mini database inside Clay. It holds **people**, **companies**, and **deals** (deals are read only, they come from your CRM). Every person or company is stored once. |
| **A record** | One person or one company in that database, with fields (name, email, domain, your own custom fields). |
| **An audience** (also called a segment) | A saved, named **filter** over people or over companies, for example "Heads of sales at SaaS companies, 50 to 200 staff". Nothing is copied into it. It is live: records move in and out as their data changes. |

One audience is either people or companies, never both. The type cannot change after it is made.

## 2. Fields and how duplicates are avoided

- Default fields exist in every workspace. People: `name`, `first_name`, `last_name`, `email`, `linkedin_url`, `phone`, `title`. Companies: `org_name` (the company name), `domain`, `headquarters_location`, `linkedin_url`, `technographics`. Both also have `signal_summary`, filled by signals.
- Your own fields get ids like `audf_...`. Never guess an id from a display name: run `clay audiences fields list --entity-type people` once and reuse the result.
- **Lookup keys stop duplicates.** When a record is written, Clay looks for an existing one by these keys and updates it instead of making a new one:
  - people: `email`, `linkedin_url`, `phone`
  - companies: `domain`, `linkedin_url`
  So always pass a LinkedIn URL or email for people, and a clean domain for companies.

## 3. What the CLI can and cannot do

| Can (read and organise) | Cannot |
|---|---|
| Count records: `clay audiences records search-count` | Write a value onto a record. That is the **write to Audiences** step (`upsert-audiences-record`) inside a workflow. |
| Find record ids, then read them (`records search-ids`, `records get`, 100 ids per call) | Upload a CSV straight into Audiences. A CSV goes through a workflow (section 4). |
| Create, update, archive audiences (segments) | Write deals (read only) |
| Create, update, delete fields (`clay audiences fields ...`) | |
| Read signal events and activity on a segment | |

## 4. Four ways to get records in

1. **A CSV.** Build a workflow with a CSV upload trigger and a final "write to Audiences" step. Then `clay workflows triggers csv upload <triggerId> --file leads.csv` links the file and `clay workflows triggers csv run <triggerId> --limit 5` runs the first 5 rows. Each row is one workflow run, so cost = rows x cost per run. Check the headers for duplicates first, and remember `csv run` is not safe to retry (it starts the whole file again).
2. **Clay search (new people or companies).** Find them with the `searches` skill, build a workflow that writes one record per run (manual trigger plus the write step), turn it into a routine (`clay routines create workflow <workflowId>`), then run the routine over the search results.
3. **Your CRM.** Connect it in the Clay app (Sources). CRM records and deals sync in.
4. **Old tables.** A workflow reads the table rows and ends with the write step. Dedupe happens through the lookup keys.

## 5. Check before you pay

Before any enrichment or search, ask the database first. Counting is free.

```bash
clay audiences records search-count --query 'count from people where email is_not_null'
clay audiences records search-count --query 'count from people where email is_null'
clay audiences fields list-values title --entity-type people      # what values a field really holds
```

**Check coverage before trusting a filter.** A filter on an empty field quietly returns nothing. Example from a real workspace: "people in Germany" returned 0, but the country field was empty on 6,994 of 7,015 people, so the 0 meant nothing. Count `is_not_null` on the field first.

## 6. Audiences (segments) worth building

Make a segment when the **message** changes, not just because you can filter.

- By role and company type: "Heads of sales, SaaS, 50 to 200 staff".
- By source: "Followers of GTM Engineer School" (store the source in a "List source" field when you write the record).
- **Work queues:** "People with no email". Point an enrichment workflow at it. As emails get found, people drop out of the segment, so the queue empties itself.
- **Suppression:** "Do not contact" (clients, Germany, Canada, past replies). Check it before any send.
- The four defaults (TAM companies, TAM contacts, ABM tier 1 companies, ABM tier 1 contacts) only if you work for one company and Audiences is your main database.

Naming: say what is in it and why, for example `People | No email | enrichment queue`. Never leave "New People segment". Archive test segments (`clay audiences archive <id>`, it only hides the filter, records stay).

Build segments as a filter (the AST in `--filter`, see Clay's `audiences` skill `filters.md`). Easiest way: make one in the app, then copy it: `clay audiences get <id> | jq .filter > filter.json`, edit, and `clay audiences create --entity-type people --name "..." --filter filter.json`.

## 7. Put segments to work

- **Enrich:** a workflow triggered by the segment (`audience_segment` trigger), enrichment steps, then the write step back onto the same records. Test with `clay workflows runs test <workflowId> --audience-segment <segmentId> --limit 5`.
- **Keep fresh:** signals (job change, new hire, funding, job post) write events onto the records. Find them with queries like `select from companies where signals.job_post.exists(activity_time >= today() - interval 30 day)`.
- **Act:** a workflow that fires when someone enters a segment, for example "new job change, then send to the sequencer".

## 8. Mistakes to avoid

1. Mixing people and companies in one audience (it is not possible, but people try with a CSV of both: split the CSV first).
2. Writing people without email or LinkedIn URL, which creates duplicates.
3. Trusting a filter on a field that is mostly empty (section 5).
4. Enriching records that already have the data. Count first.
5. Deleting a field without checking `clay audiences fields segments <fieldId>`: the delete removes that clause from every saved segment, so they silently change.
6. Pulling every record to answer "how many". Use `search-count`. `records get` has an hourly budget (default 100,000 records).
7. Duplicate and unnamed segments ("New People segment" three times). Name them, archive the rest.
8. Retrying `csv run` after a timeout. Check the runs first, or you pay twice.
