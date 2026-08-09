# skills

A personal collection of [Claude Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview).

## Skills

| Skill | What it does |
|---|---|
| [`communication-calibration`](skills/communication-calibration) | Infers how a person takes in and produces information by running performance-based tasks and observing their actual language behavior — rather than asking them to describe their own style. Outputs a portable calibration profile for any LLM's custom instructions. |

## Installing a skill

1. Download or clone this repo.
2. Zip the skill's folder (e.g. `skills/communication-calibration/`) and rename the archive to `.skill`, or use the packaging script from Anthropic's `skill-creator`.
3. Upload the `.skill` file in Claude → Settings → Capabilities → Skills.

## License

MIT
