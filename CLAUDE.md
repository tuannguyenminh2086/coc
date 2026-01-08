# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Nuxt 4 application (minimal starter) using TypeScript, Vue 3, and multiple Nuxt modules. The project uses Yarn as the package manager and Vitest for testing.

## Development Commands

```bash
# Install dependencies
yarn install

# Start dev server at http://localhost:3000
yarn dev

# Build for production
yarn build

# Preview production build
yarn preview

# Linting (via @nuxt/eslint)
# ESLint is configured through .nuxt/eslint.config.mjs
```

## Testing

The project uses Vitest with two separate test projects:

```bash
# Run all tests
yarn test

# Run tests in watch mode
yarn test:watch

# Run only unit tests (Node environment)
yarn test:unit

# Run only Nuxt component tests (Nuxt environment with happy-dom)
yarn test:nuxt

# Run tests with coverage
yarn test:coverage
```

**Test Structure:**
- `test/unit/*.{test,spec}.ts` - Unit tests that run in Node environment
- `test/nuxt/*.{test,spec}.ts` - Component/integration tests that run in Nuxt environment with happy-dom
- The Vitest config uses project-based configuration to separate these test environments

**For component tests:** Use `mountSuspended` from `@nuxt/test-utils/runtime` to mount Vue components in the Nuxt environment.

## Architecture

### Core Modules

The application uses the following Nuxt modules (configured in `nuxt.config.ts`):

- `@nuxt/a11y` - Accessibility features and validation
- `@nuxt/eslint` - ESLint integration with Nuxt-specific rules
- `@nuxt/hints` - Development hints and best practices
- `@nuxt/image` - Image optimization
- `@nuxt/scripts` - Third-party script management
- `@nuxt/test-utils` - Testing utilities for Nuxt apps
- `@nuxt/ui` - UI component library

### Directory Structure

- `app/` - Application source code (currently contains only `app.vue`)
- `public/` - Static assets served at root (favicon, robots.txt)
- `test/` - Test files organized by type (unit vs nuxt)
- `.nuxt/` - Generated Nuxt build artifacts (TypeScript configs, ESLint config, etc.)

### TypeScript Configuration

The project uses Nuxt's TypeScript project references pattern. The root `tsconfig.json` references four generated configs in `.nuxt/`:
- `tsconfig.app.json` - Client-side code
- `tsconfig.server.json` - Server-side code
- `tsconfig.shared.json` - Shared code
- `tsconfig.node.json` - Node environment code

When adding new features, respect these environment separations.

### Current Application State

The app is currently minimal with:
- A root `app.vue` component that uses `<NuxtRouteAnnouncer />` (accessibility) and `<NuxtWelcome />` (default welcome page)
- No pages, components, composables, or server routes defined yet

When expanding the application, follow Nuxt 4 conventions:
- Use the `app/` directory (not legacy `src/`)
- Pages go in `app/pages/`
- Components in `app/components/`
- Composables in `app/composables/`
- Server API routes in `app/server/api/`
