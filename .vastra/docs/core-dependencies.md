# Core Dependencies

This document provides an overview of the core dependencies used in this project template. It explains the purpose of each major library, how they fit into the stack, and any special usage notes.

## Table of Contents
- [UI & Styling](#ui--styling)
- [State Management & Forms](#state-management--forms)
- [Utilities](#utilities)
- [Development & Tooling](#development--tooling)
- [Note: shadcn/ui Local Components](#note-shadcnui-local-components)

---

## UI & Styling
- **shadcn/ui** (local): UI components living in `src/components/ui/`, built on Radix UI primitives. See [Note](#note-shadcnui-local-components).
- **tailwindcss**: Utility-first CSS framework for rapid UI development.
- **@tailwindcss/vite**: Vite plugin for seamless Tailwind CSS integration.
- **lucide-react**: Icon library for React, providing a wide range of SVG icons.
- **sonner**: Toast notification library for React.
- **react-day-picker**: Flexible date picker component for React.

## State Management & Forms
- **zustand**: Lightweight, scalable state management for React.
- **react-hook-form**: Declarative form management and validation.
- **@hookform/resolvers**: Integrates validation libraries (like zod) with react-hook-form.
- **zod**: TypeScript-first schema validation and parsing.

## Utilities
- **axios**: Promise-based HTTP client for making API requests.
- **date-fns**: Modern JavaScript date utility library.
- **vite-express**: Integrates Vite with Express for SSR or custom server logic.
- **react-router**: React Router version 7 for routing and navigation.
  - **Important:** This workspace uses React Router v7. All imports should be from `react-router`, not `react-router-dom`. The workspace does not install `react-router-dom` as it simply re-exports what's already available in `react-router`.

## Development & Tooling
- **vite**: Fast build tool and development server for modern web projects.
- **typescript**: TypeScript language support for static typing.
- **@vitejs/plugin-react**: Vite plugin for React fast refresh and optimizations.
- **@biomejs/biome**: Linting and formatting tool for code quality.
- **lefthook**: Git hooks manager for automating checks and formatting.
- **terser**: JavaScript minifier for production builds.
- **tw-animate-css**: Tailwind CSS animation utilities.
- **globals**: List of global identifiers for ESLint and other tools.
- **@types/***: TypeScript type definitions for Node, React, and ReactDOM.

---

## Note: shadcn/ui Local Components

- All UI components are **local shadcn/ui components** living in `src/components/ui/`. There is no external UI package dependency.
- **Usage:**
  - All component APIs follow the [shadcn/ui documentation](https://ui.shadcn.com/docs).
  - **Import components using the `~/components/ui/` path alias:**
    ```js
    import { Button } from '~/components/ui/button'
    import { Input } from '~/components/ui/input'
    ```
  - **Import block components from the same location:**
    ```js
    import { DataTable } from '~/components/ui/data-table'
    ```
  - The `cn()` utility for class merging is at `~/lib/utils`:
    ```js
    import { cn } from '~/lib/utils'
    ```
  - To add a new shadcn/ui component, copy the component source from [ui.shadcn.com](https://ui.shadcn.com/docs) into `src/components/ui/` and update imports to use `~/lib/utils` and `~/components/ui/`.

---

**For more details on project structure, see [Project Structure Overview](./project-structure.md).** 