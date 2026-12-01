# Monorepo

A modern monorepo following [pnpm workspaces](https://pnpm.io/workspaces) architecture with strict TypeScript configurations.

## Structure

```
monorepo/
├── apps/
│   └── frontend/        # Vite + React + TypeScript app
├── packages/
│   └── types/           # Shared type definitions
├── pnpm-workspace.yaml
├── package.json
└── README.md
```

## Getting Started

### Development

```bash
# Install all workspace dependencies
pnpm install

# Start the frontend dev server
pnpm --filter frontend dev
```

### Build All Apps

```bash
pnpm run build
```

Or use pnpm to build specific apps:

```bash
# Build only the frontend app
pnpm --filter frontend build

# Build all apps (requires a proper root package.json)
pnpm run build --workspaces
```

## Available Scripts

| Script         | Description                          |
|----------------|--------------------------------------|
| `dev`          | Start dev server in current workspace |
| `build`        | Build apps in current workspace       |
| `lint`        | Run ESLint on current workspace       |

Run any of the following commands with `pnpm --filter frontend` to target the frontend app:

```bash
# Target specific app
pnpm dev            # Start dev server for frontend
pnpm build          # Build frontend for production
pnpm lint           # Lint frontend code
```

## Development Guide

### Adding a New Package

1. Create the package folder in `packages/`
2. Initialize with `package.json`
3. Export types or libraries

### Adding a New App

1. Create the app folder in `apps/`
2. Follow the `frontend` template structure
3. Add to `pnpm-workspace.yaml`

## Tech Stack

- **Frontend**: React 19 with Vite
- **TypeScript**: Strict mode enabled
- **Build Tool**: Vite (fast HMR)
- **Package Manager**: pnpm workspaces
