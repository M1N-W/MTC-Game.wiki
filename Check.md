Check whether PROJECT_OVERVIEW.md and SKILL.md (mtc-game-conventions) still reflect the current codebase. If any section is out of date, update it.

When updating SKILL.md, target only architectural patterns — not config values, numeric stats, or feature lists that change frequently. The goal is a skill file that stays stable across game updates and does not require constant maintenance.

Also check mtc-rendering.skill for anything related to rendering. Use the skill-creator skill to evaluate and improve it if needed.

The ideal skill captures:
- Structural patterns (class hierarchy, update/draw separation, load order)
- Invariants that must never change (e.g. _tickShared() first, no state in draw())
- Cross-file dependencies that are invisible from code alone
Not: cooldown values, damage numbers, or any stat tied to BALANCE / config.js