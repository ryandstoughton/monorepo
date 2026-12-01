# Ryan Stoughton - Monorepo

A properly structured npm monorepo following the standard `apps/` and `packages/` convention.

## 📁 Structure

```
monorepo/
├── apps/                          # Application code (runs in browsers)
│   └── stoughton_me/             # Your portfolio app
├── packages/                      # Shared libraries (importable by others)
│   ├── shared-utils/              # Common utilities, helpers, types
│   │   ├── src/
│   │   │   └── index.ts           # Entry point for utilities
│   │   └── tsconfig.json
│   └── ui-components/             # Reusable React components
│       ├── src/public/
│       │   └── index.tsx          # Main export file
│       └── tsconfig.json
├── root/package.json             # Workspace configuration only
└── README.md
```

## 📝 Key Files

### `root/package.json`

- Contains **only** workspace configuration and root-level scripts
- Uses `"workspaces"` object with `"packages"` array for npm v8+ syntax
- Defines `apps/*` and `packages/*` workspace patterns
- Root scripts can target specific workspaces using `npm -w <workspace>`

### `apps/stoughton_me/package.json`

- Defines your application's dependencies and build targets
- Includes app-specific scripts (dev, build, lint)
- References shared packages from `packages/` using `"workspace:*"` version

### `packages/<pkg>/package.json`

- Defines package metadata (`name`, `version`, `main`, `types`)
- Sets up peerDependencies for required packages
- Includes build and test scripts

## 🚀 Commands

### Workspace Scripts

```bash
# Run dev server for portfolio app
npm -w apps/stoughton_me dev

# Build the app
npm -w apps/stoughton_me build

# Lint the app
npm -w apps/stoughton_me lint

# Build shared utilities package
npm -w packages/shared-utils build

# Install all dependencies (includes workspace linking)
npx workspaces/packages
```

### Workspace Reference

The monorepo uses workspace protocol for version management:
- `workspace:*` = current version of the workspace
- Allows apps and packages to depend on each other with latest versions

## 🔄 Dependencies Flow

```
apps/stoughton_me/src/components/          (imports)
└── @stoughton/shared-utils/              (utilities)
    └── src/index.ts                      (entry point)

apps/stoughton_me/src/components/          (imports)
└── @stoughton/ui-components/             (React components)
    └── src/public/index.tsx              (exports)
```

## 📦 Creating New Projects

### App (runs in browser):
```bash
npm create vite@latest apps/<app-name> -- --template react-ts
```

### Package (importable library):
```bash
npm create vite@packages/<pkg-name> -- --template ts-config-only
cd packages/<pkg-name>
mkdir -p src/public && touch src/public/index.tsx
```

## 🎯 Best Practices

1. **Apps** should always be in `apps/` folder for clarity
2. **Packages** should use scoped names (`@stoughton/*`) for internal use
3. Always reference workspaces with `"workspace:*"` version
4. Keep `root/package.json` minimal - only workspace config and root scripts
5. Package scripts should mirror app scripts (build, lint)

Enjoy building your monorepo! 🚀