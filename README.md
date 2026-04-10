# Archon Workflows

Community workflows for [Archon](https://github.com/coleam00/Archon) — the remote agentic coding platform.

## Workflows

### deep-bugfix

A thorough, human-in-the-loop bug fixing workflow that investigates before it acts.

**What it does:**

1. **Clarify** — Asks you about error logs, reproduction steps, and environment (interactive loop)
2. **Explore** — Three parallel agents investigate the feature code, connected components, and database layer
3. **Diagnose** — Cross-references all findings to identify the root cause and assess blast radius
4. **Approve** — Presents the fix plan in plain language and waits for your confirmation
5. **Implement** — Applies the fix and writes regression tests
6. **E2E Review** — Checks every layer: UI, API, business logic, database, workers, connected components
7. **Self-fix** — Automatically fixes any issues the review found
8. **Report** — Pushes changes and gives you a full summary

### deep-feature-creation

A structured, human-in-the-loop workflow for building new features from scratch.

**What it does:**

1. **Clarify** — Asks about scope, UX, constraints, and data model (interactive loop)
2. **Explore** — Three parallel agents investigate similar features, the data layer, and UI patterns
3. **Plan** — Creates a detailed implementation plan with a task checklist
4. **Plan Review** — Interactive loop where you can revise the plan until you approve it
5. **Implement** — Executes the plan task-by-task
6. **E2E Review** — Checks every layer: UI, API, business logic, database, workers, connected components
7. **Self-fix** — Automatically fixes any issues the review found
8. **Verify** — Checks every checklist item was completed
9. **Post-verify Review** — Interactive loop for you to test, ask questions, and request changes
10. **Report** — Pushes changes and gives you a full summary

**Requirements:** [Archon](https://github.com/coleam00/Archon) installed with Claude as the AI provider.

## Installation

Copy any workflow into your project's `.archon/workflows/` directory:

```bash
# Single workflow
mkdir -p .archon/workflows
cp workflows/deep-bugfix.yaml .archon/workflows/

# Or clone and copy all
git clone https://github.com/<your-username>/archon-workflows.git
cp archon-workflows/workflows/*.yaml .archon/workflows/
```

Verify it loaded:

```bash
archon workflow list
```

## Usage

```bash
# From your project directory
archon workflow run deep-bugfix "The checkout page throws a 500 error when applying a discount code"

archon workflow run deep-bugfix "Login API returns 401 even with valid credentials"

archon workflow run deep-bugfix "Dashboard charts show stale data after page refresh"

# Build a new feature
archon workflow run deep-feature-creation "Add a notification system that alerts users when their order ships"

archon workflow run deep-feature-creation "Build a settings page where users can manage their API keys"
```

## Contributing

1. Add your workflow YAML to `workflows/`
2. Add a section to this README describing what it does
3. Open a PR

Workflow files are plain YAML — see the [Archon docs](https://github.com/coleam00/Archon) for the full spec.

## License

MIT
