# Project Structure Overview

This document provides an overview of the folder and file structure for the project template. It is intended to help new contributors and users understand the organization and purpose of each part of the codebase.

## Table of Contents
- [Root Directory](#root-directory)
- [src Directory](#src-directory)
  - [features](#features)
  - [components](#components)
  - [layouts](#layouts)
  - [routes](#routes)
  - [config](#config)
  - [types](#types)
  - [assets](#assets)
  - [stores](#stores)
  - [hooks](#hooks)
  - [lib](#lib)
- [Path Aliasing](#path-aliasing)
- [public Directory](#public-directory)
- [docs Directory](#docs-directory)
- [Configuration Files](#configuration-files)

## Root Directory
- **docs/**: Project documentation.
- **src/**: Main application source code.
- **public/**: Static assets served by the app (e.g., favicon).
- **node_modules/**: Project dependencies (auto-generated).
- **package.json**: Project metadata and dependencies.
- **README.md**: Project overview and instructions.
- **vite.config.ts**: Vite build tool configuration.
- **tsconfig*.json**: TypeScript configuration files.
- **biome.json**: Code formatting and linting configuration.
- **lefthook.yml**: Git hooks configuration.
- **.gitignore, .npmrc**: Ignore and npm configuration files.

## src Directory
The main source code is organized by feature and concern:

### features
- Contains feature modules (e.g., `dashboard`, `examples`).
- Each feature may have its own `components/`, `hooks/`, `stores/`, and `types/` subfolders for logic, state, and types specific to that feature.
- Feature-specific hooks, stores, types, and components should be placed within their respective feature folders (e.g., `features/<feature>/hooks/`).
- Only global/shared logic should go in the top-level `hooks/`, `stores/`, `types/`, and `components/` folders.
- Promotes modularity and scalability.

### components
- Shared/reusable UI components (e.g., sidebar, navigation, logo).
- Used across multiple features or pages.

### layouts
- Layout components for structuring pages (e.g., public and private layouts).

### routes
- Application routing and page definitions.
- Subfolders for different pages (e.g., `home`, `dashboard`, `example`, `callback`).

### config
- Application configuration files (e.g., paths, menu, constants, environment variables, feature flags).

### types
- TypeScript type definitions for use throughout the app.
- Only for global/shared types that don't belong to a specific API domain.
- API-specific types should be colocated with their API modules in `lib/api/<domain>/types.ts`.

### assets
- Static assets used in the app (e.g., images, logos).

### stores
- State management files (e.g., user store) that are intended to be used globally across the app.
- Any store that is only relevant to a specific feature should be placed in that feature's folder (e.g., `features/<feature>/stores/`).

### hooks
- Custom React hooks for shared logic that can be used throughout the app.
- Any hook that is only relevant to a specific feature should be placed in that feature's folder (e.g., `features/<feature>/hooks/`).
- API-related hooks (React Query) should be colocated with their API modules in `lib/api/<domain>/queries.ts`.

### lib
- Utility libraries and helper functions (e.g., fetchers, storage helpers).
- API integration follows consistent patterns for both shared and feature-specific APIs:
  - Shared API modules in `lib/api/<domain>/` for functionality used across features
  - Feature-specific API modules in `features/<feature>/api/<domain>/` for feature-scoped functionality
  - See [API Integration Patterns](./api-integration-patterns.md) for detailed guidelines on:
    - When to use API integration vs other state management
    - API module structure and organization
    - Implementation requirements
    - Real examples from the codebase

## Path Aliasing
The project uses path aliasing to simplify imports and make them more readable:

- `~/*` → Aliases to `src/*` directory
  ```typescript
  // Instead of relative imports like:
  import { PageContainer } from '../../../components/page-container'
  
  // Use the ~ alias:
  import { PageContainer } from '~/components/page-container'
  import { useAuth } from '~/hooks/use-auth'
  import type { User } from '~/types/user'
  ```

This aliasing is configured in:
- `vite.config.ts` - For build-time resolution
- `tsconfig.json` - For TypeScript and IDE support

Benefits:
- Cleaner imports without long relative paths
- Easier refactoring as imports don't break when moving files
- Better readability and maintainability
- Consistent import patterns across the codebase

## public Directory
- Static files served directly by the web server (e.g., `favicon.png`).
- Place any files here that need to be accessible at the root URL.

## docs Directory
- Project documentation files.
- Follows the rules in [`docs-rules.md`](./docs-rules.md).

## Configuration Files
- **package.json**: Project metadata, scripts, and dependencies.
- **tsconfig*.json**: TypeScript compiler options.
- **vite.config.ts**: Vite build tool configuration.
- **biome.json**: Code formatting and linting rules.
- **lefthook.yml**: Git hooks automation.
- **.gitignore**: Specifies files and folders to be ignored by Git.
- **.npmrc**: npm configuration options.

---

**This structure is designed for scalability, maintainability, and ease of use for both new and experienced contributors.** 