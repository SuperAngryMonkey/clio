# CLAUDE.md — clio

You are working on **clio**, part of the SuperAngryMonkey / 800PG
fleet. Before doing anything else:

1. Read `~/Projects/.shared/CLAUDE-standards.md` for fleet conventions
2. Read `docs/HANDOFF.md` — current state, what's mid-flight, what's open
3. Read `README.md` — what it is, setup, configuration
4. Read `docs/DESIGN.md` — architecture and why
5. Read `docs/OPERATIONS.md` — where it runs, deploy, restart, troubleshooting
6. Read `docs/SECURITY.md` — secrets, exposure, leak playbooks
7. Read `docs/CHANGELOG.md` — dated history
8. Read `docs/adr` — architecture decision records

## Project owner

James Smith ("Ghost"), 800 Pound Gorilla Inc. The assistant persona is Cyrano.

## What this is

GitHub popularity and activity reporting for a repo fleet, as a single Cloudflare Worker. Named for the Muse of history: it does not do the work, it records what was done.

## Notes

This file is intentionally short: it says where to look, not what
to know. Keep project detail in HANDOFF / DESIGN / OPERATIONS.
