# Noetec development

The official place to plan and develop [Noetec](https://github.com/LonelyGriffin/noetec):
requirements, product direction, architecture notes, and the shared agent setup.
Code lives in separate repositories that are cloned into `repositories/`.
Live priorities and task status are tracked in the
[Noetec Project](https://github.com/users/LonelyGriffin/projects/1).

## Get started

```bash
git clone https://github.com/LonelyGriffin/noetec-dev.git
cd noetec-dev
git clone https://github.com/LonelyGriffin/noetec.git repositories/noetec
```

Open the development root in your editor or coding agent and work from there.
Each repository keeps its own build, test, and contribution instructions
(see its `README.md` and `docs/CONTRIBUTING.md`).

## What is here

| Path | Contents |
|---|---|
| [openspec/specs](openspec/specs) | Requirements: what Noetec must do |
| [openspec/reference](openspec/reference) | Formal documents shared by requirements: formats, layouts, field tables |
| [openspec/changes](openspec/changes) | Proposed and archived changes |
| [docs/architecture](docs/architecture) | How the code is organized |
| [docs/product](docs/product) | [Vision](docs/product/vision.md), [roadmap](docs/product/ROADMAP.md), and the accepted [local profiles and cross-vault views brief](docs/product/local-profiles-and-cross-vault-views.md) |
| `repositories/` | Local independent code-repository clones, each with its own instructions and history; not tracked by the development repository |
| [.agents/skills](.agents/skills) | Agent skills shared by the repositories |

## How changes are made

Documentation and code can be edited directly, following the instructions in
this repository and the relevant code repository. Update the affected
requirements and descriptive documentation when behavior changes.

[OpenSpec](https://github.com/Fission-AI/OpenSpec) is optional and is used only
when explicitly requested. In that mode, propose a change (proposal, design, spec
delta, tasks), get it approved by the project owner, implement it in the affected
repositories, then archive it so the specs reflect the new behavior.

Contributing code: open pull requests against the repository that holds the
code. A behavior change does not implicitly require an OpenSpec change.
