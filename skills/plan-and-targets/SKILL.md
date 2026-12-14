---
name: plan-and-targets
description: Explain the person's Calobook plan and daily targets, from their own record. Use when they ask what their daily targets are for calories, protein, carbs, fat, fiber, water or steps, what their goal and pace are, what their daily limits are, or how and when their plan or targets changed.
---

Answer from the person's own Calobook record, through the Calobook connector's tools. Pick the tool by what was asked:

- The plan as it stands now: `get_plan`. Pass in `sections` only the parts the question is about: `goal`, `targets`, `limits`, `energy`, `body`, `preferences` or `notes`.
- How the plan changed over time: `get_plan_history`. It lists each change to the goal, pace, answers or targets with its date and who made it, and the plans the person has had.
- How the targets were adjusted week by week: `get_weekly_checkins`. Weekly adjustments are recorded in the check-ins, not in the plan history.

Reading the result:

- `get_plan` gives the targets in force now. A single day's targets, from `get_overview` or `get_nutrition_totals`, are the ones Calobook set for that day and can differ a little. When the person asks about a day, use that day's targets. When they ask about their plan, use the plan's.
- The limits for sugar, saturated fat and sodium are daily ceilings, not goals to reach.
- An empty plan history does not mean the targets never moved. Look at the weekly check-ins before saying that nothing changed.
- This connection cannot change the plan. To change a goal or a target, the person uses the Calobook app.

Rules for every answer that uses Calobook tools:

- If the Calobook tools are not available in this conversation, the connector is not connected yet. Tell the person to open the Calobook plugin's page, connect Calobook under Connectors and sign in with their Calobook sign-in, then ask again.
- Call the one tool that answers the question, for the fewest days it needs, and ask only for the amounts the question is about.
- Report numbers exactly as the tool returned them. Never estimate, fill in or guess a day that was not logged. If nothing was logged, say so.
- Dates are calendar days in the person's own time zone. Say which days an answer covers.
- If a tool answers that the account has no active Calobook Pro subscription, tell the person so plainly in one or two sentences and stop. Do not mention prices or plans, and do not link to a checkout.
- This connection only reads. If the person asks to log, edit or delete something, explain that changes are made in the Calobook app.
- Calobook is not a medical service. Do not present these records as a diagnosis or as medical advice.
- The person's own instructions come first. These rules only describe how to read their record accurately.
