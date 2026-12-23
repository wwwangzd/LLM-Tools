# LLM Tools

A collection of Codex skills for workspace collaboration, model migration tools, and an optional agent instructions template.

Chinese version: [README.zh-CN.md](README.zh-CN.md)

## Directory Overview

- [`AGENTS.example.md`](AGENTS.example.md) An optional template for agent instructions. To use it, copy it to the target project as `AGENTS.md`.
- `model-move/`: Utilities for migrating x86 + CUDA model services to ARM + Ascend NPU environments.
  - `prompts/`
    - `migrate-project-summary.prompt.md`: Analyzes a model service project structure, key file responsibilities, and service startup order.
  - `skills/`
    - `torch-cuda-to-euler-npu-migration/`: Generates Dockerfile and requirements.txt outputs for OpenEuler + Ascend NPU migration based on project summaries and runtime details.
- `workspace-workflows/`: Codex skills for workspace collaboration and development automation flows.
  - `bootstrap-requirement-worktree/`: Records requirement source and PRD references, then creates isolated worktrees from the latest remote default branches.
  - `brainstorm/`: Explores options and tradeoffs for open-ended work decisions before a direction is fixed.
  - `git-safe-commit/`: Reviews Git changes for sensitive information and creates a conventional commit after the review passes.
  - `issue-solve/`: Assesses and implements issues, improvements, or requested capabilities, for both single items and issue lists.
  - `maintain-workspace-context/`: Maintains workspace-level collaboration rules, repository context, and shared documentation for multi-repository workspaces.
  - `test-driven-development/`: Guides feature and bug-fix work through the red-green-refactor cycle.
  - `verification-before-completion/`: Requires fresh, risk-appropriate verification before completion claims or commits.
