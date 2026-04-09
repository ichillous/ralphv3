---
applyTo: "**/*.{md,mdx,rst,txt}"
---

# Documentation rules

## Accuracy
- Documentation must match actual code behavior and CLI/API outputs. Verify claims against the code.
- When code changes, update all documentation that references the changed behavior.
- Do not document aspirational behavior. Document what exists now.
- Remove or update documentation for removed features. Stale docs are worse than no docs.

## Style
- Use precise, verifiable language. Avoid marketing language, superlatives, and subjective claims.
- Use active voice: "The function returns X" not "X is returned by the function."
- Code examples must be runnable and correct. Test them if possible.
- Use consistent terminology throughout. If the code calls it a "widget", the docs call it a "widget."

## Structure
- Use headings to organize content hierarchically.
- Lead with the most important information (what is this? how do I use it?).
- Keep paragraphs short (3-5 sentences max).
- Use code blocks with language tags for all code snippets.
- Use tables for structured comparisons.

## Commands and workflows
- When documenting commands, include the exact command and expected output.
- When changing developer workflows (commands, env vars, setup steps), update `.github/ralph/commands.md` if it is the canonical workflow reference.
- Prefer documenting the "what" and "why" over the "how" -- the code itself documents the "how."

## Links and references
- Use relative links for internal references (other docs in the same repo).
- Verify that all links resolve correctly.
- Prefer linking to source code over duplicating code in documentation.
