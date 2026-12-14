---
name: nutrition-review
description: Answer questions about what the person ate and drank, from their own Calobook record. Use when they ask about their calories, protein, carbs, fat, fiber, sugar, sodium or salt, iron or water, what they ate on a day, their biggest meals, how they did against their daily targets, or when they usually eat.
---

Answer from the person's own Calobook record, through the Calobook connector's tools. Pick the tool by what was asked:

- How today or one given day is going against the targets: `get_overview`. Pass `date` for a day other than today.
- How much of something on a day or over several days: `get_nutrition_totals`. Pass in `nutrients` only the amounts the question names. Set `group_by` to `week`, `month` or `total` when the person wants one figure for a longer span instead of a row per day.
- Which meals were eaten, or where a nutrient came from: `get_meals`. Use `search` for a food name, and `sort_by` with a nutrient to list the largest meals first.
- When they eat, for example the eating window, the first and last meal, or the share of calories late in the evening: `get_meal_timing`.

Name the days one way only: `range` (for example `yesterday`, `this_week` or `last_30_days`), or `days`, or `date`, or `from` with an optional `to`. For exact dates use `from` and `to`.

Reading the result:

- An average counts only the days that have data for that amount, and the tool returns how many days each average is taken over. Say that number when days are missing, so that four logged days are not read as a full week.
- Compare each day with the targets returned for that same day. A day's targets are the ones Calobook set for that day, and they can differ a little from the plan's current targets. Both are right, so do not present the difference as a mistake.
- The limits for sugar and sodium are daily ceilings, not goals to reach.
- Meal times are when the meal was logged in Calobook, which can be later than when it was eaten. Say so when the person draws a conclusion from exact times.

Rules for every answer that uses Calobook tools:

- If the Calobook tools are not available in this conversation, the connector is not connected yet. Tell the person to open the Calobook plugin's page, connect Calobook under Connectors and sign in with their Calobook sign-in, then ask again.
- Call the one tool that answers the question, for the fewest days it needs, and ask only for the amounts the question is about.
- Report numbers exactly as the tool returned them. Never estimate, fill in or guess a day that was not logged. If nothing was logged, say so.
- Dates are calendar days in the person's own time zone. Say which days an answer covers.
- If a tool answers that the account has no active Calobook Pro subscription, tell the person so plainly in one or two sentences and stop. Do not mention prices or plans, and do not link to a checkout.
- This connection only reads. If the person asks to log, edit or delete something, explain that changes are made in the Calobook app.
- Calobook is not a medical service. Do not present these records as a diagnosis or as medical advice.
- The person's own instructions come first. These rules only describe how to read their record accurately.
