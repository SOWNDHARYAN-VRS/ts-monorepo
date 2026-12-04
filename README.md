# TypeScript Monorepo Template

A reusable TypeScript monorepo template built with **pnpm workspaces**, featuring React, Express.js, and shared packages. Designed to provide a consistent development environment, reusable configurations, and a scalable project structure.

## Project Structure

```text
ts-monorepo/
├── apps/
│   ├── app/                 # React frontend application
│   └── api/                 # Express.js backend application
│
├── packages/
│   └── utils/               # Shared utility functions and modules
│
├── eslint.config.mjs        # Shared ESLint configuration
├── .prettierrc              # Shared Prettier configuration
├── .prettierignore          # Shared Prettier ignore rules
├── package.json             # Root package and workspace scripts
├── pnpm-workspace.yaml      # pnpm workspace definition
├── tsconfig.base.json       # Shared TypeScript configuration
└── README.md
```

## Features

- **pnpm Workspaces** – Manage multiple applications and packages in a single repository.
- **Shared TypeScript Configuration** – Centralized base TypeScript configuration for all projects. *
- **ESLint** – Shared linting configuration with TypeScript support.
- **Prettier** – Centralized code formatting and ignore rules.
- **React Starter Application** – Frontend application template. *
- **Express.js Starter Application** – Backend application template. *
- **Reusable Shared Packages** – Create and maintain shared utilities and libraries.
- **Workspace Build Commands** – Build individual projects or all workspace projects.
- **Package Exports** – Import shared packages through properly configured package exports. *

**Note:** Features marked with * are not fully implemented.

## Getting Started

### Prerequisites

- Node.js
- pnpm

### Installation

Clone the repository:

```bash
git clone <repo>
cd ts-monorepo
```

Install dependencies:

```bash
pnpm install
```

## Workspace Management

This repository uses pnpm workspaces to manage applications and shared packages.

Each application and package has its own `package.json` and can define its own scripts and dependencies.

### Build Individual Projects

Use `--filter` to execute commands for a specific workspace package.

```bash
# Build shared utilities
pnpm --filter utils build

# Build frontend application
pnpm --filter app build

# Build backend application
pnpm --filter api build
```

### Build All Projects

Run the build command recursively across all workspace projects:

```bash
pnpm -r build
```

pnpm uses topological execution for recursive commands by default. Workspace dependencies are built before the projects that depend on them, provided the dependencies are correctly declared.

## Code Quality and Formatting

The repository uses shared ESLint and Prettier configurations to maintain consistent code quality and formatting across projects.

### Prettier

Prettier handles code formatting, with shared configuration and ignore rules maintained at the repository root.

```bash
# Format the entire repository
pnpm format

# Check formatting without modifying files
pnpm format:check
```

### ESLint

ESLint is configured at the repository root using the flat configuration format (`eslint.config.mjs`), with TypeScript support through `typescript-eslint`.

```bash
# Lint the entire repository
pnpm lint

# Automatically fix supported lint issues
pnpm lint:fix
```

### Project-Level Commands

Formatting and linting can also be executed for individual workspace projects not in place right now.

```bash
# Format individual projects
pnpm --filter api format
pnpm --filter app format

# Lint individual projects
pnpm --filter api lint
pnpm --filter app lint
```

Each project can define its own formatting and linting scripts while reusing the shared root configurations.

### Configuration

- `.prettierrc` – Shared formatting rules.
- `.prettierignore` – Files and directories excluded from formatting.
- `eslint.config.mjs` – Shared ESLint rules and TypeScript support.
- `eslint-config-prettier` – Prevents conflicts between ESLint and Prettier.

Project-specific overrides can be added when applications require different environments or rules, such as Node.js for the API and browser globals for the frontend.

## TypeScript Configuration

A shared TypeScript configuration is maintained at the repository root.

Projects can extend the base configuration and override project-specific settings when required.

Example `tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src"]
}
```

### TypeScript Versions

The root workspace maintains TypeScript and related tooling dependencies used by ESLint and other development tools.

Individual applications and packages can declare their own TypeScript versions based on their requirements.

For example:

- Root: TypeScript 6.x for compatibility with the installed `typescript-eslint` version.
- Individual projects: TypeScript 7.x, provided their build tools and dependencies support it.

**Note:** `typescript-eslint` must support the TypeScript version used when linting a project. Having a different TypeScript version installed in an application does not automatically guarantee ESLint compatibility.

## Shared Packages

Shared packages are maintained inside the `packages/` directory and can be consumed by applications across the workspace.

For example, to use the `utils` package inside the API application:

1. Add the workspace dependency to `apps/api/package.json`:

```json
{
  "dependencies": {
    "utils": "workspace:*"
  }
}
```

2. Configure the package entry points in `packages/utils/package.json`:

```json
{
  "name": "utils",
  "version": "1.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  }
}
```

3. Build the shared package:

```bash
pnpm --filter utils build
```

4. Import it into your application:

```typescript
import { someUtility } from 'utils';
```

### Multiple Package Exports

For libraries containing multiple modules, you can expose individual entry points using subpath exports.

Example package structure:

```text
packages/utils/
├── src/
│   ├── index.ts
│   ├── auth/
│   │   └── index.ts
│   ├── users/
│   │   └── index.ts
│   └── helpers/
│       └── index.ts
└── dist/
    ├── index.js
    ├── index.d.ts
    ├── auth/
    │   ├── index.js
    │   └── index.d.ts
    ├── users/
    │   ├── index.js
    │   └── index.d.ts
    └── helpers/
        ├── index.js
        └── index.d.ts
```

Configure the exports in `packages/utils/package.json`:

```json
{
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    },
    "./auth": {
      "types": "./dist/auth/index.d.ts",
      "import": "./dist/auth/index.js"
    },
    "./users": {
      "types": "./dist/users/index.d.ts",
      "import": "./dist/users/index.js"
    },
    "./helpers": {
      "types": "./dist/helpers/index.d.ts",
      "import": "./dist/helpers/index.js"
    }
  }
}
```

You can now import individual modules:

```typescript
import { someUtility } from 'utils';
import { authenticate } from 'utils/auth';
import { createUser } from 'utils/users';
import { helper } from 'utils/helpers';
```

**Note:** The corresponding JavaScript and declaration files must exist in `dist` after building the package.

## Development

Run the development server for an individual application:

```bash
# Frontend
pnpm --filter app dev

# Backend
pnpm --filter api dev
```

Available scripts depend on the configuration of each workspace project.

## Build

Build a specific project:

```bash
pnpm --filter <package-name> build
```

Build all projects:

```bash
pnpm -r build
```

## Roadmap

The following improvements are planned to make this template more complete and production-ready.

- [ ] **Express.js Starter Template** – Improve the API starter with a clean project structure and sensible defaults.
- [ ] **React Starter Template** – Provide a ready-to-use frontend setup.
- [ ] **Library Starter Template** – Add a reusable package template with TypeScript builds and declaration files.
- [ ] **Docker Support** – Add Dockerfiles for applications and shared deployment configurations.
- [ ] **Project Documentation** – Add individual README files for applications and shared packages.

## Contributing

Contributions, suggestions, and improvements are welcome.

Feel free to open an issue or submit a pull request.
