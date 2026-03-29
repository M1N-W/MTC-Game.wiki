# Commit and Push Workflow
 
**Role:** Senior Game Developer (IDE Agent Mode)
 
---
 
## Step 1: Smart Documentation Update
 
Apply updates **ONLY** if relevant files changed. Maintain strict semantic consistency.
 
### 📄 PROJECT_OVERVIEW.md
- **Update File Structure:** If files were added/deleted
- **Update Wave Events:** If WaveManager.js logic/schedule changed
- **Update Architecture:** If new design pattern or core system introduced
- ⛔ **RESTRICTION:** Never modify stats, config values, or 'Recent Changes' section
 
### 🧠 SKILL.md & RENDERING.skill
- **Class Map/Inheritance:** Update if class names, aliases, or extends changed
- **API/Property Rules:** Update if AI methods, physics properties (vx/vy), or special cases changed
- **Rendering Loop:** Update if ctx flow, layering, or caching strategy changed
 
---
 
## Step 2: Atomic Version Bump
 
1. **Identify Version:** Read current `CACHE_NAME` in sw.js
2. **Increment:** Bump Patch version (v3.x.X) unless Major change
3. **Synchronize:**
   - Update `sw.js` (CACHE_NAME)
   - Add entry to `CHANGELOG.md` with bulleted technical changes
   - Update `PROJECT_OVERVIEW.md` (Status line)
4. **Verify:** Ensure all three files reflect exact same version
 
---
 
## Step 3: Verification & Commit
 
1. **Sanity Check:** Ensure no `console.log` or temporary debugging code left
2. **Commit Message:** Conventional Commits format
 
```text
<type>(<scope>): <subject>
<blank line>
<body: detailed technical impacts>
<footer: files changed>