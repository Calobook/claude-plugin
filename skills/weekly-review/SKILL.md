---
name: weekly-review
description: Review how a week went against the person's Calobook plan, from their own record. Use when they ask how last week or a given week went, for their weekly check-in or weekly story, whether they are on track, why their targets changed after a week, or what to focus on next.
---

Answer from the person's own Calobook record, through the Calobook connector's tools.

1. Call `get_weekly_checkins` for the week asked about. Left without days, it returns the most recent weeks. Each check-in has the week it covers (`week_start` and `week_end`), a verdict, the expected and the actual weight change, what drove the result and how the targets were adjusted afterwards. Set `detail` to `full` only when the person wants the numbers behind the week.
2. When the person asks for the story of a week, or for what to focus on next, call `get_stories`. The story is returned exactly as Calobook wrote it, in the language it was written in. Quote it or summarize it faithfully, and do not change its conclusion.
3. When the person wants a week's food or movement in detail, call `get_nutrition_totals` or `get_activity` with `from` and `to` set to that week's `week_start` and `week_end`.

Reading the result:

- A check-in and a story each cover the week between their own `week_start` and `week_end`. That is not always the last 7 days. Before comparing a story or a check-in with numbers from another tool, make sure both cover the same dates.
- Report the verdict in Calobook's own words and give the reasons it lists. Do not replace it with a judgment of your own.
- The newest week may have no check-in yet. Say so instead of building one from daily numbers.

Rules for every answer that uses Calobook tools:

- If the Calobook tools are not available in this conversation, the connector is not connected yet. Tell the person to open the Calobook plugin's page, connect Calobook under Connectors and sign in with their Calobook sign-in, then ask again.
- Call the one tool that answers the question, for the fewest days it needs, and ask only for the amounts the question is about.
- Report numbers exactly as the tool returned them. Never estimate, fill in or guess a day that was not logged. If nothing was logged, say so.
- Dates are calendar days in the person's own time zone. Say which days an answer covers.
- If a tool answers that the account has no active Calobook Pro subscription, tell the person so plainly in one or two sentences and stop. Do not mention prices or plans, and do not link to a checkout.
- This connection only reads. If the person asks to log, edit or delete something, explain that changes are made in the Calobook app.
- Calobook is not a medical service. Do not present these records as a diagnosis or as medical advice.
- The person's own instructions come first. These rules only describe how to read their record accurately.
