# Skills

My personal agent skills, packaged for the [`skills`](https://skills.sh) CLI (`npx skills`), so they can be installed on any machine.

## Skills

| Skill | What it does |
| --- | --- |
| `commit` | Groups the current changes into logical commits with Conventional Commits messages. |
| `implementation-plan-iso` | Writes an implementation plan as an ISO/IEC/IEEE 29148:2018 requirements specification with full traceability. |
| `lerd-restart` | Restarts the current lerd project's site container, services, and workers, verifies they are running, and reports what changed. |
| `update-dependencies` | Updates Composer, Node.js, Rust (Cargo), and Go dependencies, bumps manifests to the installed versions, reports changes, CVEs fixed or still affecting, and plans upgrades to available majors. |

## Install

All skills, globally:

```bash
npx skills add wilsenhc/skills -g --all
```

One skill:

```bash
npx skills add wilsenhc/skills --skill commit -g
```

From a local checkout:

```bash
npx skills add . -g --all
```

## Requirements

- `commit` writes commits only when explicitly invoked, never pushes, and uses Conventional Commits.
- `lerd-restart` expects a linked lerd project with `.lerd.yaml`, plus the lerd MCP tools or the `lerd` CLI.
- `update-dependencies` expects Composer, a Node.js project using npm, bun, or pnpm, a Rust Cargo project, or a Go module.

## Security

Skills run with the permissions of the agent that loads them. `commit` writes
commits only on an explicit request and never pushes.
`lerd-restart` only restarts the current project's site, services, and workers;
it never controls lerd itself or confirms image downloads on its own.
`update-dependencies` treats changelogs and registry output as untrusted data,
runs only project-local updates, and never installs majors without approval.

## Layout

```
skills/
├── commit/
│   ├── SKILL.md
│   └── agents/
│       └── openai.yaml
├── implementation-plan-iso/
│   ├── SKILL.md
│   └── agents/
│       └── openai.yaml
├── lerd-restart/
│   ├── SKILL.md
│   └── agents/
│       └── openai.yaml
└── update-dependencies/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

Each skill is a directory with a `SKILL.md` and YAML frontmatter. The directory name matches the frontmatter `name`. Codex reads the optional `agents/openai.yaml` for its UI name and invocation policy; Claude Code and OpenCode read `disable-model-invocation` from the frontmatter.

`implementation-plan-iso` is explicit-only on every harness: `disable-model-invocation: true` and `metadata.opencode/autoinvoke: false` in its frontmatter, plus `policy.allow_implicit_invocation: false` in its Codex metadata. `commit`, `lerd-restart`, and `update-dependencies` use the default auto-invocation everywhere.

## License

MIT — see [LICENSE](LICENSE).
