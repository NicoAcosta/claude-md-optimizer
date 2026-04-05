# CLAUDE.md Optimizer Skill

This repo contains a reusable agent skill for optimizing bloated CLAUDE.md and AGENTS.md files.

## What it does

Analyzes CLAUDE.md/AGENTS.md files and restructures them: keeps only critical content inline, extracts valuable detail to `docs/`, deletes filler. Goal: CLAUDE.md under 50 lines (hard max 100).

Covers: discovery, classification (KEEP/EXTRACT/DELETE), proposal generation, and execution with GSD marker preservation.

## Usage

Read the full skill at `skills/claude-md-optimizer/SKILL.md` for the complete workflow and reference documentation.
