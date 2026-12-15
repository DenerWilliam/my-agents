# My Agents

A collection of AI agents, skills, and harness for code review and development.

## Agents

- **reviewer** - Code reviewer that analyzes code for quality
- **coder** - Code writer that implements features

## Skills

- **code-review** - Review code for quality and best practices

## Usage

Install using agents-tool:

```bash
# Initialize agents-tool in your project
agents init

# Edit .agents/config.yaml to add this repo
# Then run:
agents gou
```

## Structure

```
my-agents/
├── agents/
│   ├── reviewer/
│   │   ├── agent.yaml
│   │   └── prompt.md
│   └── coder/
│       ├── agent.yaml
│       └── prompt.md
├── skills/
│   └── code-review/
│       └── SKILL.md
└── harness/
    └── opencode/
        └── config.json
```
essa nova linha não tinha