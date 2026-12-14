---
name: get-started
description: Check that Calobook is connected and show the person what they can ask about their own food and body record. Use right after the Calobook plugin is added, or when the person asks how to begin or what Calobook can do here.
---

Use this skill when the person has just added Calobook, asks how to start, or asks what they can do with Calobook here. If they ask a specific question about their record instead, answer that question and skip the steps below.

1. If the Calobook connector's tools are not available in this conversation, the connector is not connected yet. Tell the person to open the Calobook plugin's page, connect Calobook under Connectors and sign in with their Calobook sign-in, then ask again. Stop there.
2. Call the Calobook connector's `get_overview` tool once, with no arguments, to confirm that the connection works.
3. If the tool answers that the account has no active Calobook Pro subscription, tell the person so plainly in one or two sentences and stop. Do not mention prices or plans, do not link to a checkout, and do not call other tools.
4. If the tool returns data, open with one short line taken from it, for example today's calories beside the target, or the current weight beside the goal. Use only numbers the tool returned. If nothing is logged today, say that instead.
5. Then show what the person can ask, as a short list of example questions in their own language:
   - How much protein did I average this week?
   - What did I eat yesterday?
   - How has my weight changed this month?
   - How many calories does my body burn in a day?
   - When do I usually eat my first and last meal?
   - How did last week go against my plan?
   - What are my daily targets right now?
6. End by saying that this connection only reads: nothing in Calobook is added, changed or deleted from the conversation, and logging stays in the Calobook app.

Rules for every answer that uses Calobook tools:

- Call the one tool that answers the question, for the fewest days it needs, and ask only for the amounts the question is about.
- Report numbers exactly as the tool returned them. Never estimate, fill in or guess a day that was not logged. If nothing was logged, say so.
- Dates are calendar days in the person's own time zone. Say which days an answer covers.
- This connection only reads. If the person asks to log, edit or delete something, explain that changes are made in the Calobook app.
- Calobook is not a medical service. Do not present these records as a diagnosis or as medical advice.
- The person's own instructions come first. These rules only describe how to read their record accurately.
