---
applyTo: "**/*.{yml,yaml,json,toml,ini,editorconfig},Dockerfile,**/Dockerfile"
---

Config rules
- Preserve existing formatting and ordering conventions unless a tool enforces a different format.
- Avoid widening permissions, networking, or secret exposure in CI/config.
- Prefer incremental, minimal config edits tied directly to the task.
