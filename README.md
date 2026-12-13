# Custom Agent Skills

Composable agent skills for development workflows. Each skill is a self-contained bundle of instructions that agents load when tasks call for them.

## Usage

These skills are designed for Claude Code and compatible agents. To use them:

1. **Install the skills:**
   ```bash
   npx skills add https://github.com/sakethsusarla/skills
   ```

2. **Invoke by name** when the task matches the skill's purpose

3. **Follow the workflow** defined in each skill's SKILL.md

## Adding New Skills

To create a new skill:

1. Create a directory: `mkdir -p <skill-name>`
2. Add `SKILL.md` with YAML frontmatter and instructions
3. Follow the [Agent Skills specification](https://agentskills.io)

Skills are automatically discoverable — no registration needed.

## License

MIT
