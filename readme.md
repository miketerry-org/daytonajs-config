# @daytona/config

A simple, deterministic configuration loader for Node.js applications.

This module loads environment variables from `.env`-style files, merges them in a predictable order, applies type coercion, validates required keys, and exposes a globally cached configuration object.

---

## Installation

```bash
npm install @daytona/config
```

---

## Overview

This module:

- Loads configuration from files based on environment
- Merges multiple sources in a predictable order
- Supports overrides from `process.env`
- Automatically converts types (string → number/boolean)
- Validates required keys
- Caches config globally (singleton)
- Ensures consistent key ordering

---

## File Structure

The loader expects the following files in your project root:

```
_common.env
_development.env
_staging.env
_test.env
```

### Load Order

1. `_common.env`
2. `_${NODE_ENV}.env`
3. `process.env` overrides

---

## Usage

```js
const config = require("@daytona/config");

console.log(config.DB_HOST);
console.log(config.DB_PORT);
```

The config is loaded automatically on first import.

---

## Example .env Files

### \_common.env

```env
DB_HOST=localhost
DB_PORT=5432
SESSION_SECRET=defaultsecret
```

### \_development.env

```env
DB_USERNAME=devuser
DB_PASSWORD=devpass
```

---

## Environment Selection

The environment is determined by:

```bash
NODE_ENV=development
```

If not set, defaults to:

```
development
```

---

## Process Environment Overrides

Any matching key in `process.env` will override file values:

```bash
export DB_HOST=production-db.example.com
```

Only keys already defined in config files are overridden.

---

## Type Coercion

Values are automatically converted:

| Input   | Output  |
| ------- | ------- |
| "true"  | true    |
| "false" | false   |
| "3000"  | 3000    |
| "hello" | "hello" |

---

## Required Keys

The following keys must exist:

```js
["DB_HOST", "DB_PORT", "DB_USERNAME", "DB_PASSWORD", "SESSION_SECRET"];
```

If any are missing, the app will throw an error on startup:

```bash
Error: Missing required config value: DB_HOST
```

---

## Global Behavior

The config is stored on:

```js
global._config;
```

This ensures:

- Config is loaded only once
- Shared across all modules
- No repeated disk reads

---

## Key Sorting

All config keys are sorted alphabetically before export.

This ensures:

- Predictable output
- Easier debugging
- Stable logging and diffs

---

## Example Output

```js
{
  DB_HOST: "localhost",
  DB_PASSWORD: "devpass",
  DB_PORT: 5432,
  DB_USERNAME: "devuser",
  SESSION_SECRET: "defaultsecret"
}
```

---

## Internal Behavior

### Parsing

- Ignores comments starting with `#`
- Ignores empty lines
- Supports quoted values:

```env
KEY="value"
KEY='value'
```

---

### Merge Strategy

```js
finalConfig = {
  ...commonConfig,
  ...envConfig,
  ...processEnvOverrides,
};
```

---

## Initialization

Config is automatically initialized once:

```js
if (!global._config.__initialized) {
  loadConfig();
}
```

No manual setup required.

---

## Best Practices

- Keep shared values in `_common.env`
- Store secrets in environment-specific files
- Use `process.env` for runtime overrides (e.g. CI/CD)
- Never commit production secrets

---

## Error Handling

Missing required keys will throw immediately during startup.

This ensures:

- Fail-fast behavior
- No undefined config at runtime

---

## When to Use This Module

Use this when you want:

- A simple, zero-dependency config system
- Deterministic environment loading
- Strong guarantees around required values
- Minimal runtime overhead

---

## Limitations

- Flat key structure (no nested config)
- No schema validation (beyond required keys)
- Only loads from project root
- No dynamic reload

---

## License

MIT
