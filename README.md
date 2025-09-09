# Bun Cheat Sheet

Ultra-fast JavaScript runtime, bundler, and package manager built from scratch in Zig.

---

## Table of Contents
- [Installation](#installation)
- [Package Management](#package-management)
- [Running Scripts](#running-scripts)
- [Bundling](#bundling)
- [Testing](#testing)
- [Development Server](#development-server)
- [TypeScript Support](#typescript-support)
- [Performance Features](#performance-features)

---

## Installation

| Command | Description | Example |
|---------|-------------|---------|
| `curl -fsSL https://bun.sh/install \| bash` | Install Bun (Linux/macOS) | `curl -fsSL https://bun.sh/install \| bash` |
| `npm install -g bun` | Install via npm | `npm install -g bun` |
| `bun upgrade` | Upgrade Bun | `bun upgrade` |
| `bun --version` | Check version | `bun --version` |

## Package Management

| Command | Description | Example |
|---------|-------------|---------|
| `bun install` | Install dependencies | `bun install` |
| `bun add <package>` | Add package | `bun add react` |
| `bun add -d <package>` | Add dev dependency | `bun add -d typescript` |
| `bun remove <package>` | Remove package | `bun remove lodash` |
| `bun update` | Update all packages | `bun update` |
| `bun outdated` | Check outdated packages | `bun outdated` |
| `bun install --frozen-lockfile` | Install from lockfile only | `bun install --frozen-lockfile` |

### Performance Comparison
```bash
# Speed comparison (typical results)
npm install     # ~30s
yarn install    # ~15s  
pnpm install    # ~10s
bun install     # ~2s   ⚡ Fastest
```

## Running Scripts

| Command | Description | Example |
|---------|-------------|---------|
| `bun run <script>` | Run package.json script | `bun run dev` |
| `bun <file>` | Run JavaScript/TypeScript file | `bun index.ts` |
| `bun --watch <file>` | Run with file watching | `bun --watch app.ts` |
| `bun --hot <file>` | Run with hot reloading | `bun --hot server.ts` |
| `bunx <package>` | Run package without installing | `bunx create-react-app my-app` |

### Direct File Execution
```bash
# Run TypeScript directly (no compilation step)
bun app.ts

# Run with environment variables
NODE_ENV=production bun server.js

# Run with debugging
bun --inspect server.ts
```

## Bundling

| Command | Description | Example |
|---------|-------------|---------|
| `bun build <entry>` | Bundle application | `bun build ./index.ts` |
| `bun build --outdir <dir>` | Specify output directory | `bun build --outdir dist ./src/index.ts` |
| `bun build --minify` | Minify output | `bun build --minify ./index.ts` |
| `bun build --watch` | Watch mode | `bun build --watch ./index.ts` |
| `bun build --target=browser` | Browser target | `bun build --target=browser ./index.ts` |
| `bun build --target=node` | Node.js target | `bun build --target=node ./server.ts` |
| `bun build --splitting` | Code splitting | `bun build --splitting ./src/index.ts` |

### Advanced Bundling
```bash
# Multiple entry points
bun build ./src/index.ts ./src/worker.ts --outdir ./dist

# Custom external dependencies
bun build ./index.ts --external react --external react-dom

# Source maps
bun build ./index.ts --sourcemap

# Environment-specific builds
bun build ./index.ts --define:process.env.NODE_ENV='"production"'
```

## Testing

| Command | Description | Example |
|---------|-------------|---------|
| `bun test` | Run all tests | `bun test` |
| `bun test <file>` | Run specific test file | `bun test math.test.ts` |
| `bun test --watch` | Watch mode | `bun test --watch` |
| `bun test --coverage` | Run with coverage | `bun test --coverage` |

### Test Example
```javascript
// math.test.js
import { expect, test } from "bun:test";

test("2 + 2", () => {
  expect(2 + 2).toBe(4);
});

test("async test", async () => {
  const response = await fetch("https://api.github.com");
  expect(response.status).toBe(200);
});
```

### Test Configuration
```javascript
// bunfig.toml
[test]
coverage = true
timeout = 5000

[install]
cache = "~/.bun/cache"
registry = "https://registry.npmjs.org"
```

## Development Server

| Command | Description | Example |
|---------|-------------|---------|
| `bun --hot <file>` | Hot reloading server | `bun --hot server.ts` |
| `bun dev` | Run dev script | `bun dev` |

### Simple HTTP Server
```javascript
// server.ts
const server = Bun.serve({
  port: 3000,
  fetch(req) {
    return new Response("Hello from Bun!");
  },
});

console.log(`Server running at ${server.url}`);
```

### File Server
```javascript
// static-server.ts
import { serve } from "bun";

serve({
  port: 3000,
  fetch(req) {
    const url = new URL(req.url);
    const filePath = "./public" + url.pathname;
    
    return new Response(Bun.file(filePath));
  },
});
```

## TypeScript Support

### Built-in TypeScript
```typescript
// No configuration needed - just run .ts files directly
bun app.ts

// TypeScript with JSX
bun app.tsx

// Type checking (uses tsc)
bun tsc --noEmit
```

### tsconfig.json Integration
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "node",
    "allowImportingTsExtensions": true,
    "strict": true,
    "jsx": "react-jsx"
  }
}
```

## Performance Features

### Fast APIs
```javascript
// Optimized JSON handling
const server = Bun.serve({
  port: 3000,
  fetch(req) {
    // Bun automatically optimizes JSON parsing
    const data = { message: "Hello World", timestamp: Date.now() };
    return Response.json(data);
  },
});
```

### File Operations
```javascript
// Fast file operations
const file = Bun.file("./data.json");
const contents = await file.json(); // Optimized JSON parsing

// Write files
await Bun.write("./output.txt", "Hello World");

// Stream processing
const readable = Bun.file("./large-file.txt").stream();
```

### Environment Variables
```javascript
// Built-in env support
const port = Bun.env.PORT || 3000;
const dbUrl = Bun.env.DATABASE_URL;

// Load .env files automatically
// .env file is loaded by default
```

## Advanced Features

### SQLite Integration
```javascript
// Built-in SQLite support
import { Database } from "bun:sqlite";

const db = new Database("mydb.sqlite");
const query = db.query("SELECT * FROM users WHERE name = $name");
const users = query.all({ $name: "John" });
```

### FFI (Foreign Function Interface)
```javascript
// Call native libraries
import { dlopen, FFIType } from "bun:ffi";

const lib = dlopen("libcalculator.so", {
  add: {
    args: [FFIType.i32, FFIType.i32],
    returns: FFIType.i32,
  },
});

const result = lib.symbols.add(1, 2); // 3
```

### Hashing and Crypto
```javascript
// Built-in crypto functions
const hash = Bun.hash("Hello World");
const password = await Bun.password.hash("secret123");
const isValid = await Bun.password.verify("secret123", password);
```

## Configuration

### bunfig.toml
```toml
# Package management
[install]
cache = "~/.bun/cache"
registry = "https://registry.npmjs.org"
exact = false

# Development
[dev]
hot = true

# Build settings
[build]
target = "browser"
outdir = "./dist"
minify = true

# Test configuration
[test]
coverage = true
preload = ["./setup.ts"]
timeout = 5000
```

## Deployment

### Docker
```dockerfile
FROM oven/bun:1 as base
WORKDIR /app
COPY package.json bun.lockb ./
RUN bun install --frozen-lockfile --production
COPY . .
EXPOSE 3000
CMD ["bun", "start"]
```

### Serverless
```javascript
// Cloudflare Workers
export default {
  async fetch(request, env, ctx) {
    return new Response("Hello from Bun on Cloudflare!");
  },
};
```

---

## Resources
- [Bun Documentation](https://bun.sh/docs)
- [Bun GitHub](https://github.com/oven-sh/bun)
- [Bun Examples](https://github.com/oven-sh/bun/tree/main/examples)

---
*Originally compiled from various sources. Contributions welcome!*