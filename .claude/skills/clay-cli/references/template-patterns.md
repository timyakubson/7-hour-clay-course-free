# Proven build patterns

Ten outbound patterns from Tim Yakubson's Clay template library, read column by column. They were built as tables. In Build mode, use them as the plan for a **workflow**: same inputs, same steps, same gates, same outputs. Do not copy the table.

Each pattern lists the shared workbook link. Anyone can open it and click "Create workbook using template" to see the original.

## How every pattern is built

1. **Qualify before you pay.** A cheap AI check first (says "ICP" or "bad fit"), then enrich the company, then a second ICP check on headcount and description, and only then look for emails. Every paid step has a run condition on the step before it.
2. **Email waterfall, first valid email wins.** See SKILL.md Build mode step 4.
3. **Clean names before they reach copy.** See the `data-normalization` skill. Fallback first name is "there".
4. **Copy lives next to the data.** Email subject and body are built from `{variables}`, and the send to the sequencer (Smartlead, Instantly, HeyReach) only runs when the email is valid.
5. **Two stage when the list is big.** Stage 1 qualifies companies or jobs, stage 2 finds and contacts people, only for rows that passed.
6. **Optional do not contact list and hitlist.** A company DNC list checked before anything is spent, and an optional hitlist to scan only named companies.

## The patterns

### 1. Brick and mortar: website plus guessed email to a verified email
Link: https://app.clay.com/shared-workbook/share_V3ahiJhDsPfH
- **Input:** company website, a guessed or scraped email.
- **Steps:** validate the given email. If not valid: Google search (Serper over HTTP) for "company owner", AI reads the top 5 snippets and returns the owner's full name, find work email from name plus domain, scrape the website (own scraping key) for emails and validate each, try a person enrichment provider, and last a Claygent asked for a contact email.
- **Output:** first valid email, owner first name from the email prefix, pushed to stage 2 for the sequencer.
- **Watch out:** give every validator a run condition, or it runs on every row.

### 2. Google Maps scraping for local businesses
Link: https://app.clay.com/shared-workbook/share_7VeHZQwwwVPc
- **Input:** business type and location. Serper Maps over HTTP, one call per results page.
- **Steps:** filter on the category, AI finds the owner, find work email, validate, generic domain email as backup, AI looks on the website for an email, a "master email" formula picks the first valid one, AI pulls a first name from the email.
- **Output:** owner, master email, first name.
- **Use when:** you know the exact business type and town.
- **Watch out:** the original had two bugs, see "Mistakes found" below.

### 3. Followers of competitors
Link: https://app.clay.com/shared-workbook/share_EeMEWgjUS6nK
- **Input:** people who follow a competitor's LinkedIn page (name, title, location, company, company LinkedIn), plus the competitor's name.
- **Steps:** person ICP check, enrich company, company ICP check, find email, verify, clean first name.
- **Output:** two email drafts that name the competitor, sent to the sequencer when the email is valid.

### 4. Followers of complementary tools
Link: https://app.clay.com/shared-workbook/share_0synxlbGqgBWXqRPHX6
Same build as pattern 3. The list follows a tool that sits next to yours (their users are in the market for you), and the copy says so.

### 5. Keywords in job descriptions
Link: https://app.clay.com/shared-workbook/share_SeChixgZ9vjP
- **Input:** Clay's Find Jobs source with filters, the keywords you want, an optional hitlist and DNC list.
- **Steps:** AI checks the job matches the ICP and keyword, enrich company, company ICP check, find the right people, push to stage 2, find email, verify, clean first name.
- **Output:** email that calls out the keyword in their job post.

### 6. New in role
Link: https://app.clay.com/shared-workbook/share_9Ff5ctjXkDkg
- **Input:** Clay's Find People source filtered to recent job changes.
- **Steps:** ICP check, find email, verify, clean first name.
- **Output:** congratulations email about the first 90 days.
- **Watch out:** the original has auto run ON. Turn it off before importing, or every imported row spends credits. Use the cleaned first name in the copy, not the raw one.

### 7. LinkedIn job posts (tech roles), and 8. generic roles
Links: https://app.clay.com/shared-workbook/share_2oS2vjoguU9X (tech), https://app.clay.com/shared-workbook/share_D6txQwTfgMgp (generic, same build with a different fit prompt)
- **Input:** Find Jobs source.
- **Steps:** scrape the job page, AI checks fit and returns the hiring company domain, find hiring stakeholders, AI extracts city, title, specialty and familiarity skills, AI cleans the title and finds a similar title, AI writes the "it mentions" sentence, push to stage 2. Stage 2: find and validate email, AI writes "I noticed X months in your role" and finds a past company, dedupe, send to email and LinkedIn sequencers.
- **Output:** a 4 step email sequence plus LinkedIn messages built on the job post.

### 9. Lookalikes of current clients
Link: https://app.clay.com/shared-workbook/share_hnKUntDVYaBF
- **Input:** lookalike companies through a webhook (name, domain, description, LinkedIn, headcount, technologies).
- **Steps:** AI ICP check, find people with the right titles, push to stage 2, normalise company name, find and validate email, clean first name, optional AI opener.
- **Output:** contact plus email to the sequencer.

### 10. Full name plus website to mobile number
Link: https://app.clay.com/shared-workbook/share_0synzxrcYyAzm3YoKNz
- **Input:** full name, company website.
- **Steps:** one mobile finder call (own key), formulas pull the LinkedIn URL and credits used.
- **Watch out:** mobile lookups are the most expensive step there is. Only run it on rows that are already qualified and worth a call.

## Mistakes found in the originals (do not repeat)

1. **A filter that reads the wrong column.** "Check category" read `{rating}`, so the filter never worked. After building, test each filter on one row that should pass and one that should fail.
2. **A backwards run condition.** "Find generic email" ran when Email 1 was already valid, the opposite of what was meant. That pays for a lookup you do not need. Read every run condition out loud as "only run if ..." before the 5-row test.
3. **Steps with no run condition.** Validators and a send-to-campaign step with no gate run on every row. Every paid step and every send needs one.
4. **The same provider called twice.** One find-email step per provider per row.
5. **Auto run left on** in a template. Check it before any import.
6. **Wrong input to the name cleaner** (company domain passed as the person's LinkedIn URL).
7. **Raw names in copy** when a cleaned name was already there.
8. **"Re:" subject lines on a first email.** It fakes a reply, Smartlead rejects it on the first step, and it hurts trust. Write a real subject.
