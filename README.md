# agent-skills

A shared collection of [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills)
— reusable, model-invoked instructions that any project can pull in. Seeded from
the skills used in `multi-agent-system`; new skills are added here over time.

## Skills

| Skill | What it does |
|-------|--------------|
| [`grill-me`](skills/grill-me/) | Interview the user relentlessly about a plan or design until reaching shared understanding, resolving each branch of the decision tree. |
| [`pr-description`](skills/pr-description/) | Write a complete PR description covering the issue, the changes, and the design rationale. |
| [`prd-to-plan`](skills/prd-to-plan/) | Turn a PRD into a multi-phase implementation plan using tracer-bullet vertical slices, saved as a Markdown file in `./plans/`. |

## Layout

Each skill is a directory under `skills/` containing a `SKILL.md` with YAML
frontmatter (`name`, `description`) and the instruction body. This mirrors the
`.claude/skills/<name>/` convention, so a skill can be used in a project by
copying or symlinking its directory into that project's `.claude/skills/`.

```bash
# use a skill in another project (symlink keeps it in sync with this repo)
ln -s /path/to/agent-skills/skills/grill-me \
      /path/to/project/.claude/skills/grill-me
```

## Adding a skill

1. Create `skills/<name>/SKILL.md` with frontmatter:
   ```markdown
   ---
   name: <name>
   description: <one line — when Claude should invoke this skill>
   ---

   <the instructions>
   ```
2. Add a row to the table above.
