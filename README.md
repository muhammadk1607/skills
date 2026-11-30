# skills

My personal [Claude Code](https://claude.com/claude-code) skills, packaged as a plugin marketplace.

## Install

```
/plugin marketplace add muhammadk1607/skills
/plugin install muhammad-skills@muhammad-skills
```

Skills are then available as `/muhammad-skills:<skill-name>`.

## Local development

Each skill in `skills/` is symlinked into `~/.claude/skills/`, so edits here take effect immediately as personal skills:

```
ln -s ~/skills/skills/<name> ~/.claude/skills/<name>
```

## Adding a skill

1. Create `skills/<name>/SKILL.md` with `name` and `description` frontmatter.
2. Symlink it into `~/.claude/skills/` (above).
3. Bump `version` in `.claude-plugin/plugin.json`, commit, push.

## Skills

| Skill       | What it does                                                                                                 |
| ----------- | ------------------------------------------------------------------------------------------------------------ |
| `review-pr` | Review a teammate's PR against its issue and repo standards, agree each call with me, then post the verdict. |
