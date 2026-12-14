# Calobook

Ask Claude about your own Calobook record: meals and nutrients, water, weight, workouts and steps, daily burn, weekly check-ins and your plan. Read only.

Calobook learns your body from what you log and adjusts your plan every week. This plugin connects Claude to that record and teaches it how to read it, so you can ask about it in your own words.

## What you need

- A Calobook account with an active Calobook Pro subscription
- A Claude account

It works in Claude on the web, in the desktop and mobile apps, and in Cowork. Signing in to Calobook from the Claude Code terminal is not available yet.

## Use it

1. Add the plugin, open its page and connect Calobook under Connectors.
2. Sign in with your Calobook sign-in, read what Claude will be able to read, and select Allow.
3. Ask in plain words, for any span: one day, a week, a month or exact dates.

Things to ask:

- How am I doing today?
- How much protein did I average this week?
- What did I eat yesterday, and how close was I to my targets?
- How has my weight changed over the last 30 days?
- How did last week go against my plan?

## What is in the plugin

- The Calobook connector, which reads your record from Calobook's server at api.calobook.app
- Five skills that tell Claude which part of your record answers a question: getting started, nutrition, weight and activity, the weekly review, and the plan with its targets

## What Claude can read

- Meals with calories, protein, carbs, fat, fiber, sugar, sodium and iron, plus water
- Weight, weigh-ins and progress toward your goal
- Workouts, steps and your estimated daily burn
- Weekly check-ins and weekly stories
- Your plan, its daily targets and how it changed over time
- Body details and your food and sport preferences

## What it cannot do

It is read only. It never adds, edits or deletes anything in Calobook, and it reads only the account you connect. To log a meal or change a target, use the Calobook app.

## Data

The plugin stores nothing and runs no code of its own. When you ask a question, Claude asks Calobook's server at api.calobook.app for the part of your record that the question needs. Calobook receives the request itself, for example the dates asked for, never your conversation. What Claude reads becomes part of your conversation in Claude. The details are in the [Privacy Policy](https://calobook.app/privacy/).

## Help

[Calobook in Claude](https://calobook.app/claude/) explains connecting and disconnecting. For anything else, write to support@calobook.app.

Calobook is not a medical service. Nothing Claude tells you from your record is a diagnosis or medical advice.

## License

The files in this plugin are released under the MIT License. The Calobook name and heart logo belong to Calobook and are not covered by that license.
