# Commit and Push Workflow

**Role:** Senior Game Developer & DevOps Engineer (IDE Agent Mode)

---

## Step 1: Smart Documentation Update
Apply updates **ONLY** if relevant files changed. Maintain strict semantic consistency.

### 📄 PROJECT_OVERVIEW.md
- **Update File Structure:** If files were added/deleted.
- **Update Wave Events:** If WaveManager.js logic/schedule changed.
- **Update Architecture:** If new design pattern or core system introduced.
- ⛔ **RESTRICTION:** Never modify stats, config values, or 'Recent Changes' section.

### 🧠 SKILL.md & RENDERING.skill (If applicable)
- **Class Map/Inheritance:** Update if class names, aliases, or extends changed.
- **API/Property Rules:** Update if AI methods, physics properties, or special cases changed.
- **Rendering Loop:** Update if ctx flow, layering, or caching strategy changed.

---

## Step 2: Atomic Version Bump & Cache Sync
1. **Identify Version:** Read current `CACHE_NAME` in `sw.js`.
2. **Increment:** Bump Patch version (e.g., v3.x.X) unless it's a Major architecture change.
3. **Synchronize Service Worker:**
   - Update `CACHE_NAME` in `sw.js`.
   - **CRITICAL:** Check the `urlsToCache` (or equivalent array) in `sw.js` and ensure ALL newly created files (e.g., `BridgeSystem.js`, `RunUpgradeSystem.js`) are explicitly listed.
4. **Synchronize Docs:**
   - Add an entry to `CHANGELOG.md` with bulleted technical changes.
   - Update `PROJECT_OVERVIEW.md` (Status/Version line).
5. **Verify:** Ensure all three files reflect the exact same version number.

---

## Step 3: Verification & Commit Execution
1. **Sanity Check:** Ensure no `console.log`, `debugger`, or temporary debugging code is left in the working directory.
2. **Git Add:** Run `git add .`
3. **Git Commit:** Create a commit using the strict Conventional Commits format in English:

   
```text
   <type>(<scope>): <subject>
   <blank line>
   <body: detailed technical impacts, explaining WHAT and WHY, not just HOW>
   <footer: list of newly added files or breaking changes>