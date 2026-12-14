# confirmed-ux

An agent skill for the moment a Figma design is final and you're about to hand it to Codex. It audits every screen, specs every animation exactly, cleans up and annotates the Figma file in Dev Mode, and writes handoff notes plus an `AGENTS.md` so Codex rebuilds the design 1-to-1 instead of guessing.

## What it does

1. Reads the final Figma file and your existing handoff docs (Figma wins on conflicts).
2. Audits each screen: node IDs, exact copy, color tokens, type, spacing, radius, layout, all states, links.
3. Specs motion: trigger, duration and delay in ms, easing, animated properties with start and end values, sequence order, looping.
4. Adds Dev Mode annotations, renames default layers and binds fills to tokens.
5. Updates your notes file and `AGENTS.md` so Codex reads the notes first and follows them exactly.
6. Reports what changed and any open gaps you need to decide before shipping.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add v2ryse/confirmed-ux
```

Or manually for Claude Code:

```bash
mkdir -p ~/.claude/skills/confirmed-ux
curl -o ~/.claude/skills/confirmed-ux/SKILL.md \
  https://raw.githubusercontent.com/v2ryse/confirmed-ux/main/SKILL.md
```

For a single project, put it in `.claude/skills/confirmed-ux/SKILL.md` in the repo instead.

## Use

Tell your agent something like "I'm about to ship to Codex" and give it your Figma file link. It works best with the Figma MCP server connected so it can read and annotate the file.

## Customize

`SKILL.md` uses placeholders: `<FIGMA_FILE_URL>` and `<NOTES_FILE>`. Replace them with your own file link and notes filename if you want the skill pinned to one project, and add your product rules under step 5.

## License

MIT
