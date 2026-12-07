# Claude tutorial for data analysis: prompts, skills and a plugin

Everything you need to follow along with my Claude tutorial on YouTube. You'll start with single prompts, turn the instructions you keep repeating into skills, then bundle those skills into a plugin you can install and share with your team.

All of it runs in Claude Cowork, on data from a fictional online store.

## What's in here

```
claude-tutorial-data-analysis/
├── README.md                          you're reading it
├── store-data/                        open THIS folder in Claude Cowork
│   ├── data/
│   │   ├── orders.csv                 one row per order (money in USD)
│   │   └── customers.csv              one row per customer account
│   ├── data-dictionary.md             what every column means
│   └── metric-definitions.md          how revenue, orders and average order value are calculated
└── prompts/
    ├── 1-single-prompts.md            Level 1: three one-off questions
    ├── 2-skill-data-check.md          Level 2: your first skill
    ├── 3-skill-monthly-report.md      Level 2: your second skill
    └── 4-plugin.md                    Level 3: bundle both skills, install, run it end to end
```

## Prompt, skill, plugin: the short version

- **Prompt:** you type it, it works once. Great when you need an answer right now.
- **Skill:** a prompt you save. Claude reaches for it on its own whenever your request fits, so you stop retyping the same instructions.
- **Plugin:** a bundle of skills you install in one go. This is how your whole team gets the same setup.

Each level builds on the one before it.

## Before you start

1. Download this repo (green **Code** button, then **Download ZIP**) and unzip it.
2. Copy the `store-data` folder somewhere easy to find, like your Desktop.
3. Open Claude Cowork and point it at the `store-data` folder only, not the whole repo. That way Claude sees the data and nothing else (the prompt files would give the game away).
4. Start a fresh task.

## How to follow along

Work through the files in `prompts/` in order. Paste one prompt at a time and let Claude finish before you send the next one.

The skill prompts end with "Keep it general: work from whatever data dictionary and definitions file are in the folder." Don't skip that line. It's what makes your skills work on any data, not just this store.

There's no finished plugin in this repo, on purpose. Building it is the point.

## Your answers won't match mine word for word

Claude never writes the same reply twice, so your wording, layout and charts will look different from what you see in the video. That's fine. What matters is whether it follows the definitions in `metric-definitions.md` and checks the data before it answers. If it doesn't, tell it, then fold that fix into your skill.

## Use it on your own data

Swap in your own CSVs, then rewrite `data-dictionary.md` and `metric-definitions.md` for your tables. Those two files do most of the heavy lifting. The clearer your definitions, the less Claude has to guess.

## About the data

Everything here is fictional: the store, the customers, the names and the emails. The data runs from January 2024 through October 2026, and it's messy on purpose (like real data), so you've got something worth checking.
