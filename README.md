# agentic-dev-method

A lightweight, phase-gated method for building software with an AI agent.
Four documents, one owner per fact, output-based acceptance, human review at every gate.

**The method itself is in [devdoc/METHOD.md](devdoc/METHOD.md).**

## What's here

```
agentic-dev-method/
├── README.md          # this page
└── devdoc/
    ├── METHOD.md      # the method
    ├── SRS.md         # scaffold — requirements
    ├── SDD.md         # scaffold — design / entities
    ├── TEST_PLAN.md   # scaffold — acceptance tests
    └── PHASED_PLAN.md # scaffold — phase plan
```

The kit's `devdoc/` folder is exactly the folder a project needs. Copy it wholesale — there is nothing to select or rename.

## Usage

```bash
cp -r agentic-dev-method/devdoc my-project/devdoc
```

Then fill `devdoc/` in order — SRS → SDD → TEST_PLAN → PHASED_PLAN — and start each agent session with the bootstrap prompt in [METHOD.md §4.3](devdoc/METHOD.md#43-agent-bootstrap-prompt).

## The four documents

- **SRS** — what must the software do (`R1, R2…`)
- **SDD** — how it is structured (`E1, E2…`)
- **Test Plan** — how each entity and interface is proven acceptable (`T1, T2…`)
- **Phased Plan** — in what order, with what gate between phases (`P1, P2…`)

Read [METHOD.md](devdoc/METHOD.md) for the rules, workflow, gate checklist, and amendment protocol.

## License

MIT — see [LICENSE](LICENSE).
