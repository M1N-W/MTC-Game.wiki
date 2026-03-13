This project uses module-level JSDoc headers on every JS file, designed specifically for AI navigation.

Each header combines three things:
1. JSDoc block (/** ... */) — standard JS documentation
2. Table of Contents with L.N line references — allows grep-based navigation without reading the full file
3. Architecture notes + ⚠️ pitfall warnings — documents cross-file dependencies not visible from code alone

To navigate: grep -n "L\." on any file to jump directly to the target line.

When writing or updating a header:
- Read the actual file first — never guess line numbers
- List only ⚠️ pitfalls discovered from real sessions
- Note load order dependencies and window.* exports
- Output a targeted str_replace only — never rewrite the whole header unless the file structure changed substantially

Maintenance rule: update a header only when the file itself changed (new class, moved function, new pitfall, integration point changed, line count shifted >20 lines). Do not re-scan headers proactively.