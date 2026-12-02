# do-not-reinvent-the-wheel

An agent skill against invented answers: verify version-specific APIs and flags, search for known solutions, newer releases and open issues before touching a toolchain, SDK, library or platform, back negative claims with evidence, reuse existing helpers instead of hand-rolling or patching, and trace an error to its cause before fixing it.

Written for Claude Code; the `SKILL.md` format is also read by other agents.

## Installation

Clone the repository into the skills folder of your agent, under the skill's name:

```sh
git clone https://github.com/Santuzius/do-not-reinvent-the-wheel-skill.git ~/.claude/skills/do-not-reinvent-the-wheel
```

For a single project, use `<project>/.claude/skills/do-not-reinvent-the-wheel` instead. Start a new session and check that `do-not-reinvent-the-wheel` appears in `/skills`.

## Always on

The rules apply to every coding task, so loading them on demand is not enough. In Claude Code, import the file into your user-level `CLAUDE.md` with a line of its own: `@~/.claude/skills/do-not-reinvent-the-wheel/SKILL.md`. Other agents: add the file to their always-on instructions.

## License

MIT, see [LICENSE](LICENSE).
