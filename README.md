# Self-useful Skills

Codex skills that capture repeatable engineering knowledge in a form other people can use without relying on the original author's memory.

## Skills

### `toi-engineering-handover`

Build or rewrite layered engineering handover (TOI) guides. A new maintainer reads a two-minute main page first, opens one detail page per question when needed, and follows annotated links back to the records earlier owners left behind.

Version 0.10.0 makes these layers the default deliverable: an index when several items change hands, a short main page, focused detail pages, and links to predecessor documents with a note on what each one answers and whether it is still accurate. The coverage checklist moves to a separate author page so completeness no longer makes the main page longer. The evidence boundary, diagram guidance, and reader acceptance checks from earlier versions remain.

The skill is a complete folder: keep `SKILL.md`, `references/`, and `assets/` together when copying or updating it.

## Use a skill

Copy the selected skill folder into your Codex skills directory, usually `$CODEX_HOME/skills/<skill-name>` or `~/.codex/skills/<skill-name>`. Preserve its internal folder structure so linked references and templates remain available.

## Add or update a skill

Keep each skill in its own top-level folder with a `SKILL.md` entrypoint. Put substantial, task-specific guidance in linked `references/` files and reusable output files in `assets/`. Update this index when adding a skill.
