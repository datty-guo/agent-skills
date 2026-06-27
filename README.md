# agent-skills

A collection of reusable Agent Skills.

## What is this?

This repository stores custom **Agent Skills** — self-contained packages of
instructions, scripts, and resources that an AI agent can load on demand to
perform specialized tasks.

## Structure

```
agent-skills/
├── README.md
└── skills/
    └── example-skill/
        └── SKILL.md
```

Each skill lives in its own folder under `skills/` and contains a `SKILL.md`
file describing what it does and how to use it.

## Adding a new skill

1. Create a new folder under `skills/`, e.g. `skills/my-skill/`.
2. Add a `SKILL.md` describing the skill.
3. Add any supporting scripts or resources in the same folder.

## License

MIT
