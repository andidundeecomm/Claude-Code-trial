# tsconfig

Shared TypeScript configuration for the monorepo.

## Usage

Add the package to your app's `devDependencies`:

```json
{
  "devDependencies": {
    "@monorepo/tsconfig": "workspace:*"
  }
}
```

Then extend it in your `tsconfig.json`:

```json
{
  "extends": "@monorepo/tsconfig/base.json"
}
```
