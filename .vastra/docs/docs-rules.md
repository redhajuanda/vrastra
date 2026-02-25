# Documentation Generation Rules

This document defines the rules and best practices for AI agents and human contributors to generate and organize documentation (`.md` files) under the `docs` folder. Follow these rules to ensure documentation is clear, consistent, and useful for both humans and AI.

## Table of Contents
- [File Organization](#file-organization)
- [Document Structure](#document-structure)
- [Content Guidelines](#content-guidelines)
- [AI Agent Instructions](#ai-agent-instructions)
- [Example Template](#example-template)

## File Organization
- **All documentation must be placed in the `docs/` folder.**
- **Each topic or feature should have its own markdown file.**
  - Example: `docs/feature-x.md`, `docs/api-overview.md`
- **Use kebab-case for filenames.**
  - Example: `feature-x.md`, `api-overview.md`
- **Add a short, descriptive title at the top of each file.**

## Document Structure
- **Start with a top-level heading (`# Title`) that clearly describes the topic.**
- **Include a brief summary or purpose statement at the beginning.**
- **Use clear, hierarchical headings (`##`, `###`, etc.) to organize content.**
- **Use bullet points, numbered lists, and code blocks where appropriate.**
- **Add a table of contents for long documents (optional, but recommended).**
  - Consider adding a table of contents if the document has more than 3 sections or exceeds 100 lines.

## Content Guidelines
- **Be concise and precise.**
- **Use simple language and avoid ambiguity.**
- **Explain all acronyms and domain-specific terms on first use.**
- **Provide examples (code, usage, etc.) whenever possible.**
- **Reference other documentation files using relative links.**
  - Example: `[See Project Structure](./project-structure.md)`
- **If a section is incomplete, add a clear `TODO` note.**
- **For images or other assets, use kebab-case for filenames and place them in a dedicated `docs/assets/` folder.**
- **Any new documentation file generated or manually created must be added to the `README.md` file in the `docs/` folder, so all documentation can be easily mapped and discovered.**

## AI Agent Instructions
- **Always check for existing documentation before creating new files.**
- **Update existing files if the topic already exists, instead of duplicating.**
- **Maintain consistency in formatting and terminology across all docs.**
- **If unsure about structure or content, refer to this `docs-rules.md` file.**
- **Document any assumptions or decisions made during generation.**
- **If documentation becomes outdated or deprecated:**
  - Mark it clearly at the top of the file:
    ```markdown
    > **Deprecated:** This document is no longer maintained.
    ```
  - Or move it to an `archive/` subfolder within `docs/`

## Example Template
```markdown
# [Title of the Document]

Brief summary of the document's purpose.

## Table of Contents
- [Section 1](#section-1)
- [Section 2](#section-2)

## Section 1
Details...

## Section 2
Details...

<!-- ... more sections as needed ... -->
```

**By following these rules, AI agents can generate organized, context-aware, and maintainable documentation to support the project.** 