---
applyTo: "**/*.{yml,yaml,json,toml,ini,env.example,editorconfig},Dockerfile,**/Dockerfile,docker-compose*.yml,.github/workflows/**"
---

# Configuration rules

## Formatting and conventions
- Preserve existing formatting, indentation, and key ordering conventions in the file.
- If a tool enforces a specific format (e.g., `prettier` for JSON, `yamllint`), follow the tool's format.
- Use comments to explain non-obvious configuration values. Config without context is a maintenance burden.
- Keep config DRY: use YAML anchors, JSON references, or environment variable substitution where the format supports it and the file already uses these patterns.

## Security
- Never add secrets, tokens, API keys, or credentials to config files tracked by version control.
- Use environment variables or secret management tools for sensitive values.
- Do not widen permissions (file permissions, network access, container privileges) unless the task explicitly requires it and the change is documented.
- In CI/CD configs, prefer least-privilege: only request the permissions the job needs.
- Review any changes to auth, CORS, CSP, or security headers carefully.

## Minimal changes
- Make the smallest config change that achieves the task objective.
- Do not reorganize config files "while you're in there."
- Do not upgrade dependency versions unless the task requires it.
- Do not add optional/nice-to-have config unless the task requires it.

## CI/CD specific
- CI workflow changes should be tested against the actual CI environment expectations.
- Document why a CI step exists if it's not obvious from the step name.
- Pin action versions to specific commits or tags (e.g., `actions/checkout@v4`), not `latest`.
- When adding new CI steps, ensure they match the local development commands in `.github/ralph/commands.md`.

## Docker specific
- Use specific base image tags, not `latest`.
- Order Dockerfile instructions for optimal layer caching (dependencies before source code).
- Do not run containers as root unless absolutely necessary.
- Minimize the number of layers and the final image size.

## Schema validation
- If the config format has a schema (JSON Schema, YAML schema), validate against it.
- If the repo has config validation tests, run them after changes.
