# First line library

Forty opening lines from Tim Yakubson's library, with where the data comes from. Use them in Build mode when the user wants a personalised first line, and pick the one that matches the data the workflow already has (no extra lookup if you can avoid it).

Every AI prompt here follows one shape: **visit or read the input, find one thing, and output it inside my prefix.** Example: `Follow my prefix: "Noticed you're hiring for a {job title}". Replace the curly brackets with the simplified job title of the open role. If unsure, output "ignore".` Always give an "ignore" or empty fallback, and a formula that drops the line when it is empty.

## Company lines

| # | Opening line | Data from | Prompt idea |
|---|---|---|---|
| 1 | I saw {name} was a {job title} so guessing you do {process}? | Find contacts at company | formula only |
| 2 | Was on your website and had some ideas: 2 ways to lift conversions to {their call to action} | Claygent on website | pick 2 website mistakes from a fixed list (no blog, no clear CTA, slow, poor mobile, broken links...) and suggest 2 fixes in a set prefix |
| 3 | Noticed you've grown X% in the last 6 months | Company growth data | avoid, see below |
| 4 | Noticed you're hiring for a {job title} | Claygent or job data | find an open role at the domain, output in prefix with the simplified title |
| 5 | Came across {company 1} and {company 2} from your portfolio | Claygent (VC sites) | return 2 to 3 portfolio companies as a comma list, nothing else |
| 6 | Was on your website and saw you work with {client} | Claygent | one company named in testimonials or case studies, else "ignore" |
| 7 | I saw your recent post about {topic} | LinkedIn post enrichment | summarise the topic in a few words |
| 8 | Saw you help businesses in {industry} | Claygent | one industry their clients are in, casual wording (fintech, not financial technology) |
| 9 | Can see your website traffic changed | Web traffic data | formula |
| 10 | Congrats on the new funding round | Funding data | formula |
| 11 | I saw you have / don't have {technology} on your site | Technographics | formula |
| 12 | Given you have {headcount} people | Company enrichment | avoid, see below |
| 13 | Given you were founded in {year} | Company enrichment | formula |
| 14 | Just came across your Instagram page | Instagram enrichment | |
| 15 | Just came across your Twitter page | Twitter enrichment | |
| 16 | Just came across this article about your company | Google News | |
| 17 | Saw this update about your company | Company news data | |
| 18 | Was on your site and saw your pricing was {price} for the {plan} plan | Claygent | one plan and its price, plan named as on the site |
| 19 | We've helped companies similar to you such as {clients} | Lookalike data | |
| 20 | Saw your Glassdoor rating was only {stars} | Claygent | star rating in prefix |
| 21 | Your competitors X, Y and Z are doing... | Claygent | |
| 22 | Saw you just launched {product} | Claygent | only if launched recently, else "ignore" |
| 23 | Congrats on the recent IPO | IPO data | |
| 24 | Saw the testimonial from {company} | Claygent | same as 6 |
| 25 | I was just checking out {product} on your website | Claygent or store data | the product they sell, in prefix |
| 26 | Can see you have 5 people in DevOps | Find contacts at company | avoid, see below |
| 27 | We've delivered for other companies in {industry} | Company enrichment | formula |
| 28 | Came across the {name} newsletter | Claygent | name of their newsletter, else "ignore" |
| 29 | I saw your site bounce rate was {number} | Web traffic data | |
| 30 | Noticed you had a {button name} button on your site | Claygent | find a contact or book demo button, name it |
| 31 | I was on your website and noticed you don't capture phone numbers | Claygent | check the lead form |

## Person lines

| # | Opening line | Data from | Prompt idea |
|---|---|---|---|
| 32 | P.S. Congrats on the recent promotion | Person enrichment (job history) | formula on dates |
| 33 | P.S. Congrats on the new role | Person enrichment | formula on dates |
| 34 | Noticed you went to {school} | Person enrichment | formula |
| 35 | Noticed from your LinkedIn you achieved {certification} | Person enrichment | certification name in prefix, conversational |
| 36 | Came across your profile through {mutual connection} | Person enrichment | |
| 37 | Saw your recent LinkedIn post about {topic} and that got me looking at {thing} | Person enrichment | latest post in prefix |
| 38 | Saw your background in {finance / sales / marketing} | Claygent on LinkedIn profile | background in under 3 words, in prefix, ends with a full stop |
| 39 | Cheesy opener: "I bet your inbox is {funny relevant part}, so I'll {other part}" | AI on the company description | strict format, fallback when nothing fits |
| 40 | Back at {past company}, could you imagine the hassle of... | Claygent on LinkedIn profile | one past full time employer before the current one |

## Avoid

Lines 3, 12 and 26 quote headcount, team size or growth numbers. They read as automated and are easy to get wrong. Use a pain-led guess plus a question instead.
