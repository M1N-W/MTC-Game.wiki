Establish and enforce a project-wide convention that every JavaScript file must open with a single, self-contained JSDoc header whose sole purpose is to accelerate AI-assisted navigation and maintenance.  
The header must be composed of exactly three contiguous sections inside one `/** … */` block:

1. Standard JSDoc `@module`, `@fileoverview`, and key `@exports` tags that document the file’s public API.  
2. A “Table of Contents” subsection that lists every top-level symbol, class, or function on its own line, prefixed with `L.<line-number>` (e.g., `L.42  class Router`).  
3. An “Architecture & Pitfalls” subsection that contains:  
   - Load-order dependencies (e.g., “must load after `config.js`”).  
   - `window.*` or global assignments produced by this file.  
   - ⚠️ items: only concrete pitfalls observed during real debugging sessions—no speculative warnings.  

Navigation contract:  
Running `grep -n ‘L\.’ <file>` anywhere in the repo must return every TOC entry with its exact line number, allowing an AI or human to jump straight to the definition without opening the file.

Header authoring rules:  
- Open the real file, parse its AST or structure, and record the actual line numbers—never estimate.  
- Add or remove TOC lines only when symbols are added, deleted, or moved.  
- Add a ⚠️ pitfall only after reproducing the issue; remove it once the underlying code is fixed.  
- When the file changes, emit a minimal `str_replace` patch that updates only the affected TOC lines and pitfall notes—never regenerate the entire header unless the symbol count or line order has shifted by more than 20 lines.  

Maintenance policy:  
Update the header exclusively in the same commit that alters the file’s logic (new class, relocated function, new pitfall, changed integration point, or cumulative line shift >20). Do not schedule periodic header reviews or bulk refreshes.
## 📋 JSDoc Template
```javascript
/**
 * Description สั้นๆ ของ function/class
 * * @param {Type} paramName - Description
 * @returns {Type} Description
 * @throws {ErrorType} When/why it throws
 * @example
 * // Code example
 * const result = functionName(arg);
 */
 
/**
 * Class description
 * * @class
 * @extends ParentClass
 * @property {Type} propertyName - Description
 */