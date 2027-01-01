# BHappy Ops Suite — Agent Development Standards

> Extends the org-level standards at [combsmith/.github/AGENTS.md](https://github.com/combsmith/.github/blob/main/AGENTS.md).
> This file defines project-specific conventions for the BHappy Ops Suite module.

## Project Overview

The BHappy Ops Suite is a BMAD Method extension module providing three
specialized AI agents (Morgan/SRE, Riley/DevOps, Sam/Security) and eight
guided workflows for production readiness planning. It also provides skills
for event-driven engineering: modeling events, building slices and proving
rules. The codebase is
content-only: markdown workflow definitions, YAML configuration, and
output templates.

- **Type:** BMAD Method extension module (content-only: markdown + YAML)
- **Agents:** Morgan (SRE), Riley (DevOps), Sam (Security)
- **Workflows:** 8 guided workflows for production readiness planning
- **Event-driven skills:** `bgr-model-events`, `bgr-build-slice` and `bgr-prove-rules` carry out the org standard for event-driven services. They link to its rules and do not restate them.
- **Output:** Planning artifacts saved to `{bgr_artifacts}/` directory. The event-driven skills write to the paths the org standard names.

### Key Files

- `src/module.yaml` — Module configuration and installation prompts
- `src/module-help.csv` — Complete skill registry with dependencies
- `src/agents/` — Agent persona definitions
- `src/workflows/` — Guided multi-step workflows

## Repository Structure

```
src/
├── agents/           # Agent persona definitions (SKILL.md + manifest)
├── workflows/        # Guided multi-step workflows
│   └── {name}/
│       ├── SKILL.md              # Entry point
│       ├── bmad-skill-manifest.yaml
│       ├── workflow.md           # Orchestrator
│       ├── steps/                # Sequential step files
│       └── templates/            # Output document templates
├── skills/           # Standalone skills (single-step, no workflow structure)
│   └── {name}/
│       ├── SKILL.md
│       ├── bmad-skill-manifest.yaml
│       ├── references/   # Optional detail, read only when needed
│       └── templates/    # Optional output templates
├── templates/        # Shared templates (production readiness checklist)
├── module.yaml       # Module configuration
└── module-help.csv   # Skill registry
```

## Tech Stack

- **Type:** Content-only (Markdown + YAML — no compiled code)
- **Runtime:** None (workflow definitions executed by the BMAD Method runtime)
- **Validation:** PyYAML (`pip install pyyaml`) for YAML syntax checks
- **CI:** GitHub Actions — validate YAML, module structure, module-help.csv, skill integrity, gitleaks secret scan

## Local Dev Commands

```bash
# Install validation dependency
pip install pyyaml

# Validate all YAML files
status=0
files=$(find . \( -name '*.yaml' -o -name '*.yml' \) -not -path '*/node_modules/*' -not -path '*/.git/*') || { echo "YAML file discovery failed"; status=1; }
while IFS= read -r file; do
  if ! python3 -c "import yaml, sys; yaml.safe_load(open(sys.argv[1], encoding='utf-8'))" "$file"; then
    echo "Invalid YAML: $file"
    status=1
  fi
done <<< "$files"

# Validate skill and workflow structural integrity (main test command)
bash tools/validate-skills.sh || status=1

# Validate repo-settings script coverage
bash tools/test-repo-settings.sh || status=1

exit $status
```

**Note:** The validation block above is intended to be saved as a script file and executed, not pasted directly into an interactive shell, since `exit $status` will terminate your shell session. To run the checks interactively, execute each `bash tools/…` command separately.

### Secret Scan (mirrors CI `secret-scan` job)

Run this separately before opening a PR — especially after adding templates, workflow docs, or config examples that might contain accidental credentials. Requires [gitleaks](https://github.com/gitleaks/gitleaks#installing) to be installed locally.

```bash
# Scan git history for secrets
gitleaks detect --source . --redact --verbose --exit-code 1

# Also scan working-tree files for uncommitted secrets
gitleaks dir --redact --verbose --exit-code 1
```

The CI `secret-scan` job (`.github/workflows/ci.yml` starting at line 172, with the gitleaks step at line 189) runs this same command and will fail the workflow on any detected secrets. Running it locally first avoids a CI-blocking failure after push.

## Required Environment Variables

None — this is a content-only repository with no runtime secrets or API keys.

## Testing Framework

No test runner. Structural validation is performed by `bash tools/validate-skills.sh`, which checks:

- SKILL.md and `bmad-skill-manifest.yaml` present for every agent and workflow
- `workflow.md`, `steps/`, `templates/` present for every workflow
- Step file naming convention (`step-NN-*.md`)
- Relative path references in workflow.md, step files, and standalone skill files resolve to real files
- Template frontmatter: workflow templates require both `status` and `stepsCompleted`; standalone and shared templates require only `status`
- Every agent, workflow, and standalone skill directory is registered in `module-help.csv`
- `module-help.csv` menu codes are unique and exactly 2 characters
- Config variable references exist in `module.yaml`

## Development Standards

### Skill File Conventions

- Every SKILL.md MUST have YAML frontmatter with `name` and `description` fields
- Every workflow directory MUST contain: SKILL.md, bmad-skill-manifest.yaml, workflow.md, steps/, templates/
- Every agent and workflow MUST be registered in `module-help.csv`
- Step files are numbered sequentially: `step-01-init.md`, `step-02-*.md`, etc.
- Step files MUST include mandatory execution rules block
- Step files MUST present [C]ontinue / [R]evise menus and halt for user input

### Content Quality

- Markdown tables must use standard syntax (`| col | col |`) — no double pipes
- YAML frontmatter must be valid (parseable by standard YAML parsers)
- Template variables use `{{variable}}` or `{variable}` syntax consistently
- Config variables reference `{bgr_artifacts}`, `{bgr_maturity}`, `{communication_language}`, etc.

### Cross-Workflow Consistency

- Workflows that reference other workflow outputs must use the discovery pattern (sharded-first logic)
- Quality gates in step-05-validation must be verifiable and specific
- Cross-workflow coherence checks must reference actual artifacts, not hypothetical ones
- The production readiness checklist must be updated by every workflow's validation step

### Module Registration

- New agents must be added to module-help.csv with correct phase, dependencies, and menu code
- New workflows must specify `preceded-by` dependencies in module-help.csv accurately
- Module.yaml must reflect the correct agent/workflow counts

### Security

- No secrets, API keys, or credentials in any file
- No permission bypass directives (e.g., flags that skip tool authorization checks)
- Agent configs must not include overly permissive tool authorizations
- SKILL.md files must not instruct agents to bypass security controls

## CI Checks

All PRs must pass:
- **CI Validate** — YAML validation, module structure, module-help.csv consistency
- **AgentShield** — Agent config security (secrets scan, permission bypass detection, frontmatter validation)
- **CodeQL** — SAST scanning for GitHub Actions
- **SonarCloud** — Code quality analysis
- **Claude Code** — AI-assisted PR review
