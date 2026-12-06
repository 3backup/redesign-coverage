# Redesign coverage

Find behavior that disappeared during a redesign. Give your coding agent the existing product, the proposed version and the requirements you care about. It will trace each requirement through both versions and return a report with evidence.

The review is useful before approving a redesign or handing it to engineering. It can cover form fields, validation, roles, error states and end-to-end paths. It works with local source files and HTML prototypes. With static screens it can report what is visible and flag interactions that still need a working prototype.

## Install for one project

Copy the entire [skill folder](skills/redesign-coverage) to the location for your agent, keeping its `assets` directory alongside `SKILL.md`. Start a session in the project where the skill was installed.

| Agent | Project location | Invoke |
| --- | --- | --- |
| Codex | `.agents/skills/redesign-coverage/` | `$redesign-coverage` |
| Claude Code | `.claude/skills/redesign-coverage/` | `/redesign-coverage` |

Both installations use the same files. [Codex skill discovery](https://developers.openai.com/codex/skills/) · [Claude Code skill discovery](https://code.claude.com/docs/en/skills)

## Try it in two minutes

1. Make the [room-booking example](examples/room-booking) available in your project. Open `baseline.html` in a browser and try booking a room for a group of seven. Change the date of the separate reservation, R-42. Repeat with `redesign.html`.
2. Invoke the skill and provide the following request.

   > Review the room-booking redesign against requirements.md. Compare baseline.html with redesign.html. Report each requirement, the evidence in each version and the outcome for a visitor.

3. Compare the result with the [example report](examples/room-booking/report.md). For another run, use `control.html` as the candidate. Give the agent only the skill, requirements and the two versions selected for comparison. The control passes when all four requirements are preserved, including changing the date under Reservation details.

The demo works by opening the HTML files directly. Each file uses its own synthetic reservation data, clears edits on reload and makes no network requests. There is no account or Figma setup.

## Review a real change

Provide the relevant previous version, candidate, requirements and any approved changes. Identify which user roles and entry points are in scope. Use fixtures or local previews for interactive checks. The [report template](skills/redesign-coverage/assets/report-template.md) separates direct observations, intentional changes, missing behavior and questions the supplied evidence leaves open.

## License

[MIT](LICENSE)
