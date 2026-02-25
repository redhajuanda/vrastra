---
name: vastra-vite-template
description: Documents the Vite React + TypeScript template structure, commands, build modes, and conventions. Use when working in this project, running dev/build/preview/test commands, understanding project structure, or configuring environment builds.
---

# Vite Template

## Prerequisites

- Node.js v18+
- pnpm v8+

## Quick Start

```bash
pnpm install
pnpm dev
```

## Path Alias

Use `~` for `src/`:

```typescript
import { Component } from '~/components/Component'
```

## Project Structure

```
├── public/                  # Static files
├── src/                     # Main source code
│   ├── assets/             # Static assets (images, icons)
│   ├── components/         # Shared UI components
│   ├── config/             # App configuration
│   ├── features/           # Feature modules
│   │   ├── dashboard/      # Dashboard feature
│   │   └── examples/       # Example features
│   ├── hooks/              # Custom React hooks
│   ├── layouts/            # Layout components
│   ├── lib/                # Utility libraries
│   ├── routes/             # Route definitions
│   ├── stores/             # State management
│   └── types/              # TypeScript types
```

## Build Modes

| Command | Environment | Notes |
|---------|-------------|-------|
| `pnpm build:dev` | Development | Source maps enabled |
| `pnpm build:staging` | Staging | `index.html` imports from CDN (`VITE_APP_CDN_ASSET_PATH`) |
| `pnpm build:production` | Production | Full optimization, CDN asset path |

Staging and production builds reference assets from the CDN URL in their respective `.env` files, not from local `dist/`.

## Key Commands

| Category | Command |
|----------|---------|
| Dev | `pnpm dev` (dev.sicepat.com:8000) |
| Build | `pnpm build`, `pnpm build:dev`, `pnpm build:staging`, `pnpm build:production` |
| Preview | `pnpm preview`, `pnpm preview:dev`, `pnpm preview:staging`, `pnpm preview:production` |
| Test | `pnpm test`, `pnpm test:ui`, `pnpm test:coverage`, `pnpm test:ci` |
| Quality | `pnpm format`, `pnpm check`, `pnpm lint` |

## Additional Resources

For detailed documentation on project rules, patterns, and core dependencies, see [reference.md](reference.md) or `docs/README.md` if present.
