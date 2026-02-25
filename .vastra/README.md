# Documentation Guide

This guide provides an overview of all documentation files available in the `docs` folder. Use this as a starting point to navigate and understand the available resources for this project template.

## Table of Contents
- [AI Agent Integration Guide](#ai-agent-integration-guide)
- [Documentation Generation Rules](#documentation-generation-rules)
- [Project Structure Overview](#project-structure-overview)
- [Component Patterns](#component-patterns)
- [Route Patterns](#route-patterns)
- [Route Authorization](#route-authorization)
- [Core Dependencies](#core-dependencies)
- [Form Patterns](#form-patterns)
- [API Integration Patterns](#api-integration-patterns)
- [shadcn/ui Components](#shadcnui-components)
- [Access Layer Component](#access-layer-component)
- [Menu Configuration](#menu-configuration)
- [Testing Patterns](#testing-patterns)

## AI Agent Integration Guide
- **File:** [ai-agent-integration.md](.docs/ai-agent-integration.md)
- **Description:** Practical guide explaining how this Vite template enables AI-powered development workflows through structured documentation. Details how the `docs/` folder serves as an AI-readable knowledge base, allowing AI agents to understand project patterns and generate standardized code. Includes developer workflow recommendations with context establishment strategies, iterative development processes, and common development scenarios. Covers best practices for AI agent users, documentation authors, and project maintainers to maximize AI effectiveness while preserving code quality.

## Documentation Generation Rules
- **File:** [docs-rules.md](.docs/docs-rules.md)
- **Description:** Defines the rules and best practices for generating and organizing documentation in this project. Includes guidelines for file organization, structure, content, and AI agent-specific instructions.

## Project Structure Overview
- **File:** [project-structure.md](.docs/project-structure.md)
- **Description:** Provides a detailed overview of the folder and file structure of the project template, including the purpose of each major directory and best practices for organizing code and documentation.

## Component Patterns
- **File:** [component-patterns.md](.docs/component-patterns.md)
- **Description:** Outlines the standardized patterns and code style guidelines for React components, including organization guidelines for both global components (`~/components/`) and feature-specific components (`~/features/*/components/`). Includes detailed instructions for component structure, placement decisions, TypeScript usage, documentation, and best practices.

## Route Patterns
- **File:** [route-patterns.md](.docs/route-patterns.md)
- **Description:** Documents the routing system organization, including file structure patterns for both simple and nested routes, path management, code splitting strategies, and best practices for route implementation. Includes detailed examples and guidelines for organizing route-specific components.

## Route Authorization
- **File:** [route-authorization.md](.docs/route-authorization.md)
- **Description:** Comprehensive guide to implementing route-level authorization using the RouteGuard component. Covers the difference between authentication and authorization, security layers, usage patterns, best practices, and common scenarios. Includes detailed examples for protecting routes with permissions, handling unauthorized access, and integrating with the application's three-layer security model (authentication, route authorization, and UI authorization).

## Core Dependencies
- **File:** [core-dependencies.md](.docs/core-dependencies.md)
- **Description:** Provides an overview of all core dependencies used in the project, including UI, state management, utilities, and tooling. Includes notes on using shadcn/ui local components and the `cn()` utility.

## Form Patterns
- **File:** [form-patterns.md](.docs/form-patterns.md)
- **Description:** Guide to form implementation principles in the project using React Hook Form, Zod, and shadcn/ui components. Covers core principles, validation approaches, submission handling, and comprehensive best practices for building maintainable, accessible, and user-friendly forms. The patterns described are guidelines that can be adapted based on specific requirements.

## API Integration Patterns
- **File:** [api-integration-patterns.md](.docs/api-integration-patterns.md)
- **Description:** Outlines the standardized patterns and best practices for API integration, including API client setup with automatic token refresh, request handling, feature-specific error handling, data transformation using feature helpers, and React Query integration. Includes detailed examples of type definitions, query/mutation hooks, and guidelines for when to use centralized vs. custom error handling.

## shadcn/ui Components
- **File:** [shadcn-ui-components.md](.docs/shadcn-ui-components.md)
- **Description:** Comprehensive guide to using the local shadcn/ui components in `src/components/ui/`, including usage patterns, component documentation, best practices, and customization guidelines. Covers both base components and the custom DataTable block component.

## Access Layer Component
- **File:** [access-layer.md](.docs/access-layer.md)
- **Description:** Documentation for the AccessLayer component, which provides declarative permission-based rendering control for UI elements. Includes detailed usage examples, best practices for resource and permission naming, and common use cases for protecting UI elements based on user permissions.

## Menu Configuration
- **File:** [menu-configuration.md](.docs/menu-configuration.md)
- **Description:** Comprehensive guide to the application's menu configuration system, including structure definition, permission-based access control, and icon integration. Covers menu item properties, nested navigation, best practices for path management and permission structure, and provides detailed examples of various menu configurations.

## Testing Patterns
- **File:** [testing-patterns.md](.docs/testing-patterns.md)
- **Description:** Outlines the standardized testing patterns and best practices for the project, including unit tests, integration tests, and component tests. Covers the testing stack (Vitest, React Testing Library, MSW), directory structure, common patterns, and best practices for writing maintainable tests. Includes detailed examples for testing components, hooks, stores, and API integrations.

---

**Note:**
- As new documentation files are added, update this README to keep it current and useful for both AI agents and human contributors.
- This README serves as the main entry point for project documentation.
- All code examples provided in the documentation files serve as illustrations of the explained rules and patterns. The actual implementation in the codebase may differ while still adhering to these established rules and patterns. Use the examples as guidance for understanding the concepts rather than as exact code to copy. 