---
applyTo: "**/*.{ts,tsx,js,jsx,mjs,cjs,py,go,rs,java,kt,cs,cpp,c,h,hpp,rb,php,swift,scala}"
---

Code change rules
- Match existing conventions in the nearest module/package. Do not introduce new layering or patterns unless the repo already uses them.
- Prefer minimal diffs. Avoid drive-by refactors and formatting-only edits.
- Error handling must be explicit at boundaries (I/O, network, parsing, external tools).
- Keep public APIs stable unless the task explicitly requires breaking changes; document any intentional break.
- Add/adjust tests when behavior changes.
