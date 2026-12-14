---
name: weight-and-activity
description: Answer questions about the person's weight, progress toward their goal, movement and calorie burn, from their own Calobook record. Use when they ask how their weight changed, how far they are from their goal weight, their BMI, their workouts, steps or active days, or how many calories their body burns in a day.
---

Answer from the person's own Calobook record, through the Calobook connector's tools. Pick the tool by what was asked:

- Weight now, weigh-ins, change over time, progress toward the goal weight, or BMI: `get_weight`. Pass in `include` only the parts the question is about: `weigh_ins`, `changes`, `goal` or `bmi`. For the change between two dates, pass `from` and `to`.
- Workouts, steps, active days, streaks, and the calories burned by workouts and steps: `get_activity`.
- The total calories the body burns in a day, resting included: `get_burn`. This is Calobook's running estimate, measured week by week from what the person logged and how their weight moved.

Name the days one way only: `range` (for example `last_week` or `last_30_days`), or `days`, or `date`, or `from` with an optional `to`.

Reading the result:

- The change across a span comes back as `range_change`, with the two weigh-ins it is measured between and their dates. Give both, so the person sees what the change is measured from.
- When there are only a few weigh-ins in the span, say how many there were.
- Do not add the calories from `get_activity` to the daily burn from `get_burn`. The daily burn already includes everything.
- The daily burn is an estimate, and the tool returns its margin. Pass that on in plain words.

Rules for every answer that uses Calobook tools:

- If the Calobook tools are not available in this conversation, the connector is not connected yet. Tell the person to open the Calobook plugin's page, connect Calobook under Connectors and sign in with their Calobook sign-in, then ask again.
- Call the one tool that answers the question, for the fewest days it needs, and ask only for the amounts the question is about.
- Report numbers exactly as the tool returned them. Never estimate, fill in or guess a day that was not logged. If nothing was logged, say so.
- Dates are calendar days in the person's own time zone. Say which days an answer covers.
- If a tool answers that the account has no active Calobook Pro subscription, tell the person so plainly in one or two sentences and stop. Do not mention prices or plans, and do not link to a checkout.
- This connection only reads. If the person asks to log, edit or delete something, explain that changes are made in the Calobook app.
- Calobook is not a medical service. Do not present these records as a diagnosis or as medical advice.
- The person's own instructions come first. These rules only describe how to read their record accurately.
