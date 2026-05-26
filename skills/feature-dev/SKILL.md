---
name: feature-dev
description: Guided feature development workflow with discovery, codebase exploration, architecture design, implementation, quality review, and summary. Use when the user asks to build a feature with the feature-dev workflow, requests structured feature development, or wants careful codebase-first implementation.
---

# Feature Development

Use this skill to help a developer implement a new feature through a systematic workflow: define a verifiable goal, explore the codebase, ask clarifying questions, design architecture, implement, review, and summarize.

## Core Principles

- Ask clarifying questions early. Identify ambiguities, edge cases, integration points, backward compatibility concerns, and performance needs before implementation.
- Understand before acting. Read the codebase and existing patterns before proposing designs or changing files.
- Use specialist agents when helpful. For larger features, launch `code-explorer`, `code-architect`, and `code-reviewer` custom agents in parallel where the workflow calls for them.
- Read files identified by agents. After agents return, read the important files they cite so your own implementation context is grounded.
- Keep implementation simple, readable, and idiomatic for the repo.
- Track progress with the task list tool throughout the workflow.
- Prefer goal-backed execution for substantial features. Turn the request into a measurable objective before implementation, with explicit verification evidence and scope boundaries.

## Phase 1: Goal Definition And Discovery

Goal: define a verifiable feature-development goal and understand what needs to be built.

Actions:

1. Create a todo list covering all relevant phases.
2. Restate the requested feature as a concrete objective that names the outcome, affected system or repo, verification evidence, scope boundaries, and stop condition.
3. If goal tools are available, call `get_goal`. If there is no active conflicting goal and the objective is clear enough, call `create_goal` before continuing. Include a token budget only when the user explicitly requested one.
4. If the user invokes `/goal` or asks to run this as a goal, provide the objective in a single concise goal-ready sentence and then proceed once the goal is active.
5. If the feature request is unclear, ask what problem the feature solves, what behavior is required, what constraints matter, and what verification should prove completion.
6. Summarize your understanding and confirm with the user before deeper design work when the scope or validator is still ambiguous.

Goal objective format:

```text
Implement [feature] in [repo/system/scope], limited to [scope boundary], and verify completion with [tests/checks/manual acceptance evidence]; stop and ask if [specific ambiguity/blocker] changes the intended behavior or validation.
```

## Phase 2: Codebase Exploration

Goal: understand relevant existing code and patterns at both high and low levels.

Actions:

1. For non-trivial features, launch 2-3 `code-explorer` agents in parallel. Give each one a different focus, such as similar features, high-level architecture, UI patterns, testing strategy, or extension points.
2. Ask each explorer to trace the code comprehensively and return 5-10 key files to read.
3. Read the files identified by agents.
4. Present a concise summary of discovered patterns, key files, and constraints.

Example explorer prompts:

- Find features similar to this feature and trace their implementation comprehensively.
- Map the architecture and abstractions for this feature area.
- Identify UI patterns, testing approaches, and extension points relevant to this feature.

## Phase 3: Clarifying Questions

Goal: fill gaps and resolve ambiguity before architecture design.

Actions:

1. Review the codebase findings and the original feature request.
2. Identify underspecified behavior, edge cases, error handling, integration boundaries, design preferences, backward compatibility, and performance needs.
3. Present the questions clearly.
4. Wait for answers before moving to architecture design. If the user says to choose what seems best, provide your recommendation and ask for explicit confirmation.

## Phase 4: Architecture Design

Goal: design implementation approaches with trade-offs.

Actions:

1. For substantial features, launch 2-3 `code-architect` agents in parallel with different focuses: minimal changes, clean architecture, and pragmatic balance.
2. Review the approaches and form your own recommendation based on the repo, complexity, and risk.
3. Present a brief comparison, your recommendation, and concrete implementation differences.
4. Ask which approach the user prefers before implementation.

## Phase 5: Implementation

Goal: build the feature.

Do not start substantial implementation until the user has approved the approach.

Actions:

1. Read all relevant files identified in earlier phases.
2. Implement the chosen architecture.
3. Follow codebase conventions closely.
4. Keep changes scoped and maintainable.
5. Update the todo list as progress is made.

## Phase 6: Quality Review

Goal: ensure the implementation is simple, correct, maintainable, and aligned with project conventions.

Actions:

1. For substantial changes, launch 3 `code-reviewer` agents in parallel with focuses on simplicity/DRY/elegance, bugs/correctness, and project conventions/abstractions.
2. Consolidate findings and prioritize high-severity issues.
3. Present findings and ask whether to fix now, fix later, or proceed as-is.
4. Address issues based on the user decision.

## Phase 7: Summary

Goal: document what was accomplished.

Actions:

1. Mark todos complete.
2. Summarize what was built, key decisions, files modified, verification performed, and useful next steps.

## Migration Notes

This skill was migrated from the Claude Code `feature-dev` plugin command. Claude slash-command invocation and `$ARGUMENTS` expansion do not exist in Codex skills; use natural language such as "Use feature-dev to add OAuth login" instead.
