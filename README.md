# Agent skills

## [project-context](project-context/SKILL.md)

Build a small Markdown knowledge base that people and coding agents can navigate together. Link tasks to the rules, code and checks needed to resume work across sessions. Start with the [fictional inventory map](project-context/examples/project-index.md) to see how the notes fit together.

## Install

Review the skill before installing it. Install the entire `project-context/` directory, including `references/` and `examples/`. If you already have a copy, check which version your agent loads before installing another.

### Codex

Ask Codex to run its [skill installer](https://developers.openai.com/codex/skills/):

```text
$skill-installer install https://github.com/Dantalian5/agent-skills/tree/main/project-context
```

### Hermes Agent

Use the [GitHub skill source](https://hermesagent.com/docs/user-guide/features/skills):

```sh
hermes skills install Dantalian5/agent-skills/project-context
```

## Try it

Start with a read-only request in a project:

> Use project-context to audit the existing knowledge index. Identify one missing route from a user question to its implementation and tests. Do not edit files.

For a new project:

> Use project-context to establish a minimal internal knowledge index. Reuse existing documentation and check publication boundaries first.

For shared work, point the assigned issue to a repository-relative task path and item number, for example `docs/tasks/003-reservation-expiry.md`, item `3.2.2`. Both agents need a checkout containing that task. The skill does not synchronize repositories or assign issues.
