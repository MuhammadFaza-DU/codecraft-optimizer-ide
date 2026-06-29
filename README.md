# CodeCraft Optimizer

A coding-assistant skill for agent/IDE environments, designed to preserve answer quality even when prompts are short, ambiguous, or informal.

## What It Does

- Treats short prompts like "benerin errornya", "review", or "optimize" as serious engineering intent.
- Clarifies ambiguity with focused questions instead of guessing.
- Chooses between asking, inspecting targeted context, or answering directly based on cost and risk.
- Assumes an agent/IDE host with file, command, and edit access.
- Requires honest verification reporting: no fake tests, builds, audits, benchmarks, or file inspection.
- Handles high-stakes areas like auth, payment, migrations, secrets, production, public APIs, and user data conservatively.

## Files

- `SKILL.md` - main skill instructions.
- `references/` - focused supporting guides loaded only when needed.
- `agents/openai.yaml` - UI metadata for compatible skill tools.

## Usage

For skill-compatible tools, use this folder directly or package it as a `.skill` archive.

## Safety

This repository is intended to contain only reusable instructions. Do not commit API keys, `.env` files, private logs, proprietary source code, or user data.
