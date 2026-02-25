---
name: vastra-docs-generation
description: Documents rules for generating and organizing documentation in the Vastra template. Use when creating or updating docs, adding new documentation files, or maintaining the docs folder.
---

# Vastra Documentation Generation

## Location

All docs in `docs/` (or `.vastra/docs/`). Use kebab-case filenames.

## Document Structure

- Top-level `# Title` heading
- Brief summary at start
- Hierarchical headings (`##`, `###`)
- Table of contents for long docs (3+ sections or 100+ lines)

## Content Guidelines

- Be concise and precise
- Explain acronyms on first use
- Provide code examples
- Reference other docs with relative links: `[See X](./other-doc.md)`
- Add `TODO` for incomplete sections
- Images in `docs/assets/` with kebab-case names

## AI Agent Instructions

- Check for existing docs before creating new ones
- Update existing files instead of duplicating
- Maintain consistent formatting and terminology
- Add new docs to `docs/README.md` (or `.vastra/README.md`) for discoverability

## Deprecation

- Mark deprecated: `> **Deprecated:** This document is no longer maintained.`
- Or move to `archive/` subfolder

## Template

```markdown
# [Title]

Brief summary.

## Table of Contents
- [Section 1](#section-1)

## Section 1
Details...
```

## Additional Resources

See `.vastra/docs/docs-rules.md` for full rules.
