# Monorepo

A Turborepo + pnpm monorepo.

## Structure

```
.
├── apps/
│   └── api/        # Fastify backend API
└── packages/
    └── tsconfig/   # Shared TypeScript config
```

## Getting Started

```bash
pnpm install
pnpm dev
```

## Tasks

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start all apps in development mode |
| `pnpm build` | Build all apps and packages |
| `pnpm lint` | Lint all apps and packages |
| `pnpm clean` | Clean all build outputs |
