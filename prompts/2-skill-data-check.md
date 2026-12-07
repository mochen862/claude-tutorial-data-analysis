# Level 2: skill 1, data check

A skill is a prompt you save. Once it exists, Claude uses it by itself whenever your request fits, so you stop retyping the same instructions.

This first skill makes Claude check the data before it answers anything.

## Create the skill

```
Create a skill called data-check. Before any analysis, it should read data-dictionary.md and metric-definitions.md, run a quick health check on the data (repeated orders, test orders, messy values like country codes, and months that aren't finished yet), show me the top issues, one line each, and then answer my question. Keep it general: work from whatever data dictionary and definitions file are in the folder.
```

## Run it

```
Run the data check on this folder.
```

## What to look for

- One line per issue. If you get an essay, tell Claude to keep it short and update the skill.
- The issues you'd want any analyst to catch: duplicate rows, test orders, inconsistent country codes and a month that isn't finished.
- Claude may write a small script inside the skill to run the checks. That's normal, and it means the check runs the same way every time.

Next up: `3-skill-monthly-report.md`.
