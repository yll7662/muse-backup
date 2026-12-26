# Recurring Podcast Start Timing

## Apply the agreed start

- Treat the base skill instruction to deliver the first episode now as applying only when no episode in the series has been delivered yet and the user has not named a future start or cadence that puts the first scheduled episode later.

- Create only the schedule when the user agrees to a recurring cadence after hearing a sample or first episode, or when you have already told the user the date of the next episode. Confirm that next scheduled date and do not generate or deliver another episode in the same turn.

- Do not manually trigger or test run a newly created recurring podcast schedule in a way that delivers an episode to the user, unless the user explicitly asks for an episode now. Verify the schedule by reading it back instead.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a one-off bonus episode as a clear choice only when the start timing is genuinely ambiguous or an immediate episode might delight the user. Keep the agreed cadence as the default, and generate the bonus only after they accept.
