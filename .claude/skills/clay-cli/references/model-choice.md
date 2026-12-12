# Choosing the AI model for each step

Models and prices change every few months, so this file gives the method, not a fixed list. Check it at build time.

## 1. Use the provider the user already pays for

Ask once in Train and record it in the preferences file: which AI keys are connected in Clay (Anthropic / Claude, Google / Gemini, OpenAI / GPT), or none (Clay's own credits). Use that provider. Do not add a second provider just for one step.

## 2. Pick the tier by the job

| Job | Tier | Examples today (check what is current) |
|---|---|---|
| Clean a name, pull a field out of text, yes or no on clear data, format a sentence from a prefix | Smallest, cheapest | Claude Haiku, Gemini Flash Lite or Flash, GPT mini |
| Qualify against ICP rules, judge fit from a description, write a personalized line | Middle | Claude Sonnet, Gemini Flash or Pro, GPT standard |
| Research on the web (Claygent) | Start smallest, move up only if the bake off says so | same as above |

The biggest model is almost never worth it in Clay. It costs more per row and tends to overthink short tasks.

## 3. Check what is current, then let the bake off decide

1. Look at the models Clay offers in the AI action today, and at the provider's pricing page.
2. Pick the newest model in the right tier. Older models in the same tier are usually both worse and not cheaper.
3. For any step that runs on thousands of rows, test two or three models on the same 5 (or 20 to 50 hand checked) rows, and keep the cheapest one that is right. See the bake off in `clay-cli`'s SKILL.md, Improve mode.
4. Write the winner per job into the preferences file under "Providers", so the next build does not repeat the test.

## 4. The actual rule on "Auto"

Clay's "Auto" model choice is fine while a student is still learning and testing. **Once a step runs at volume, pick the model on purpose** using the method above, rather than leaving it on Auto indefinitely. This supersedes any older guidance in this repo that simply says "leave the model on Auto" with no condition attached.

Settings that help any model:
- Ask for JSON output with named fields (`response`, or `result`, `confidence`, `reasoning`) and pull fields out with a formula step.
- For research, ask for a confidence level so low confidence answers can be routed to a backup (see Improve mode).
