# Claygent prompt patterns (workflows)

From Tim Yakubson's Clay session (10 Nov 2026), updated for workflows. Claygent is Clay's AI web researcher. `clay-table-planner`'s own `references/claygent-prompts.md` is the table-flavored version of this same pattern, written for a student's first table build.

## The pattern: input, what to do, output

1. **Input.** Say what the input is. Example: `The input is: {full name}`
2. **What to do.** One clear task. Example: `Based on this input, go and find me the LinkedIn profile URL of the person.`
3. **Output.** Say exactly what to return. Example: `Output the LinkedIn profile URL and nothing else.`

Then define the output field and its type (for example URL).

## Example 1: find a LinkedIn URL from a full name and company

```
The inputs are: {full name} and {company domain}
Based on these inputs, go and find me the LinkedIn profile URL of the person.
Only output one LinkedIn profile URL, the most likely, and nothing else.
```

## Example 2: find the company website from a name and LinkedIn URL

```
The inputs are: {full name} and {LinkedIn URL}
Find me the website URL of the company where this person works.
Output just the website URL and nothing else.
```

## Settings

- Pick the model with `model-choice.md`: the user's own provider, the smallest current model that gets it right. An expensive model overthinks and gives worse output.
- Ask for JSON with named fields (`result`, `confidence`, `reasoning`) and give a fallback ("ignore", or "no luck") so empty answers are easy to filter.
- Sanity test first: search `{name} LinkedIn profile URL` in Google. If a person cannot find it, the AI will struggle too.
- Test 5 rows before the full run.
- Ask for a confidence level in the output if you plan to route low confidence answers to a backup (for example Exa).

## When it goes wrong

| Problem | Fix |
|---|---|
| Many empty answers | Add a second input (company domain, email domain or LinkedIn URL), tighten the task, keep the model on Auto |
| Two answers returned | Add `Only output one, the most likely.` |
| Same name, wrong person | Add the company domain or email domain as an input |
| Accuracy stuck | Run the bake off in `clay-cli`'s SKILL.md, Improve mode, step 2 |

## Cost notes (approximate, check Clay's pricing)

- Claygent with your own Anthropic key costs very little beyond Clay's own charge. Add the key in Clay under connected accounts. Never paste a key into the chat.
- Email and mobile waterfalls are the most expensive steps. Cheapest provider first, stop at the first verified result.
