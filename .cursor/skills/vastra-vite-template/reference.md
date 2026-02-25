# Vite Template Reference

## Vastra Pattern Skills

This project includes Vastra-specific skills in `.cursor/skills/` for patterns documented in `.vastra/docs/`:

| Skill | Use When |
|-------|----------|
| `vastra-project-structure` | Deciding where to put files |
| `vastra-component-patterns` | Creating React components |
| `vastra-routing` | Adding routes, navigation |
| `vastra-route-authorization` | Protecting pages with RouteGuard |
| `vastra-access-layer` | Permission-based UI visibility |
| `vastra-forms` | Building forms (RHF, Zod) |
| `vastra-api-integration` | API calls, React Query |
| `vastra-shadcn-ui` | UI components, styling |
| `vastra-menu-config` | Sidebar/menu configuration |
| `vastra-testing` | Writing tests |
| `vastra-docs-generation` | Creating/updating docs |

## Setup

```bash
pnpm install
```

## Available Commands

### Development

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start development server with HMR on dev.sicepat.com:8000 |

### Building

| Command | Description |
|---------|-------------|
| `pnpm build` | Build for production |
| `pnpm build:dev` | Build for development environment |
| `pnpm build:staging` | Build for staging environment |
| `pnpm build:production` | Build for production environment |

### Preview

| Command | Description |
|---------|-------------|
| `pnpm preview` | Preview the build result on port 8000 |
| `pnpm preview:dev` | Preview development build on dev.sicepat.com:8000 |
| `pnpm preview:staging` | Preview staging build on dev.sicepat.com:8000 |
| `pnpm preview:production` | Preview production build on dev.sicepat.com:8000 |

### Testing

| Command | Description |
|---------|-------------|
| `pnpm test` | Run tests with Vitest |
| `pnpm test:ui` | Run tests with Vitest UI |
| `pnpm test:coverage` | Run tests with coverage report |
| `pnpm test:ci` | Run tests in CI mode |

### Code Quality

| Command | Description |
|---------|-------------|
| `pnpm format` | Format code using Biome |
| `pnpm check` | Run Biome checks |
| `pnpm lint` | Run linter |

## Build Configuration

### Environment Modes

- **Development** (`pnpm build:dev`): Uses `.env.development`, source maps enabled
- **Staging** (`pnpm build:staging`): Uses `.env.staging`, optimized build. Creates `index.html` that imports assets from CDN URL in `VITE_APP_CDN_ASSET_PATH`, not from local `dist/`
- **Production** (`pnpm build:production`): Uses `.env.production`, full optimization. Same CDN behavior as staging

### Build Optimizations

- **Asset Organization**: JS in `assets/js/`, other assets in `assets/[ext]/`
- **Minification**: Terser with console and debugger removal
- **Code Splitting**: Optimized chunk sizes, 1MB warning limit
- **CDN Support**: Configurable via `VITE_APP_CDN_ASSET_PATH`
