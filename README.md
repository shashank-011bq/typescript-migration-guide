# TypeScript Migration Guide

> A practical, opinionated guide to migrating JavaScript projects to TypeScript — for developers who want to ship, not just read docs.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## What This Is

A no-fluff reference for teams migrating JavaScript codebases to TypeScript. Covers:

- Setting up TypeScript from zero
- Incremental migration strategies (file by file, not big bang)
- Common TypeScript errors and how to fix them
- React + TypeScript patterns
- Zod, ESLint, and tooling integration
- Automating the conversion with AI

**→ Use [js2ts.com](https://js2ts.com) to automatically convert JavaScript files to TypeScript with AI**

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Incremental Migration Strategy](#incremental-migration-strategy)
3. [tsconfig Reference](#tsconfig-reference)
4. [Common Error Fixes](#common-error-fixes)
5. [React + TypeScript Patterns](#react--typescript-patterns)
6. [Utility Types Cheatsheet](#utility-types-cheatsheet)
7. [Zod Integration](#zod-integration)
8. [ESLint + TypeScript](#eslint--typescript)
9. [AI-Assisted Conversion](#ai-assisted-conversion)

---

## Quick Start

```bash
# Add TypeScript to an existing project
npm install --save-dev typescript @types/node

# Generate tsconfig
npx tsc --init
```

Minimal `tsconfig.json` for migration:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "allowJs": true,
    "checkJs": false,
    "strict": false,
    "outDir": "./dist",
    "rootDir": "./src",
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

Start with `strict: false` and `allowJs: true`. Enable strictness incrementally.

---

## Incremental Migration Strategy

**Step 1 — Add TypeScript without changing any code**

```bash
npm install --save-dev typescript
npx tsc --init
```

Set `allowJs: true`, `checkJs: false`. Build still works. Zero migration yet.

**Step 2 — Rename files one at a time**

```
utils/format.js → utils/format.ts
```

Fix type errors in that file only. Don't touch other files.

**Step 3 — Fix errors with types, not `any`**

```typescript
// Before
function getUser(id) { ... }

// After
function getUser(id: string): Promise<User> { ... }
```

**Step 4 — Enable strict mode file by file**

Add `// @ts-check` at the top of files you want strict checking on before enabling `strict: true` globally.

**Step 5 — Enable `strict: true` globally**

Once all files are converted, enable `strict: true`. Fix remaining null/undefined errors.

---

## tsconfig Reference

| Option | What It Does | Recommended |
|--------|-------------|-------------|
| `strict` | Enables all strict checks | `true` for new projects |
| `allowJs` | Allow .js files in compilation | `true` during migration |
| `checkJs` | Type-check .js files | `false` during migration |
| `strictNullChecks` | null and undefined are separate types | `true` |
| `noImplicitAny` | Error on implicit `any` types | `true` |
| `esModuleInterop` | Simpler default imports | `true` |
| `skipLibCheck` | Skip type checking of .d.ts files | `true` |
| `paths` | Path aliases (e.g. @/components) | Configure if using aliases |

---

## Common Error Fixes

| Error | Meaning | Quick Fix |
|-------|---------|-----------|
| [TS2345](https://js2ts.com/typescript-error/ts2345) | Argument type mismatch | Narrow type before passing |
| [TS2339](https://js2ts.com/typescript-error/ts2339) | Property doesn't exist on type | Add property to interface |
| [TS2304](https://js2ts.com/typescript-error/ts2304) | Cannot find name | Add import or install @types |
| [TS2322](https://js2ts.com/typescript-error/ts2322) | Assignment type mismatch | Fix value or widen type |
| [TS2531](https://js2ts.com/typescript-error/ts2531) | Object possibly null | Add null check or use `?.` |
| [TS2532](https://js2ts.com/typescript-error/ts2532) | Object possibly undefined | Add undefined check or `??` |
| [TS2307](https://js2ts.com/typescript-error/ts2307) | Cannot find module | Install @types or check path |
| [TS7006](https://js2ts.com/typescript-error/ts7006) | Parameter implicitly any | Add type annotation |
| [TS2741](https://js2ts.com/typescript-error/ts2741) | Missing required property | Add property or make optional |
| [TS2554](https://js2ts.com/typescript-error/ts2554) | Wrong argument count | Match parameter count |
| [TS2366](https://js2ts.com/typescript-error/ts2366) | Function lacks ending return | Add return for all branches |
| [TS2349](https://js2ts.com/typescript-error/ts2349) | Expression is not callable | Check value is actually a function |
| [TS2454](https://js2ts.com/typescript-error/ts2454) | Variable used before assigned | Initialize with default value |
| [TS2352](https://js2ts.com/typescript-error/ts2352) | Unsafe type cast | Fix type or cast via unknown |
| [TS7031](https://js2ts.com/typescript-error/ts7031) | Destructured param implicitly any | Add type to parameter |
| [TS2769](https://js2ts.com/typescript-error/ts2769) | No overload matches this call | Match args to an overload |

→ [Full list of TypeScript error fixes](https://js2ts.com/typescript-error-codes)

---

## React + TypeScript Patterns

```typescript
// Component props
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: "primary" | "secondary";
  disabled?: boolean;
}

const Button: React.FC<ButtonProps> = ({ label, onClick, variant = "primary", disabled }) => (
  <button onClick={onClick} disabled={disabled} className={variant}>
    {label}
  </button>
);

// useState with type
const [user, setUser] = useState<User | null>(null);

// useRef with DOM type
const inputRef = useRef<HTMLInputElement>(null);

// Event handlers
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  setValue(e.target.value);
};

// Generic fetch hook
function useFetch<T>(url: string): { data: T | null; loading: boolean; error: string | null } {
  const [data, setData] = useState<T | null>(null);
  // ... useEffect fetch logic
  return { data, loading, error };
}
```

→ [Full React + TypeScript guide](https://js2ts.com/react-typescript)

---

## Utility Types Cheatsheet

```typescript
type PartialUser    = Partial<User>;          // all props optional
type RequiredUser   = Required<User>;         // all props required
type UserPreview    = Pick<User, "id"|"name">; // select props
type NoPassword     = Omit<User, "password">; // exclude props
type RoleMap        = Record<string, "admin"|"user">;
type ImmutableCfg   = Readonly<Config>;
type ApiResult      = ReturnType<typeof fetchUser>;
type FetchArgs      = Parameters<typeof fetchUser>;
```

→ [Full utility types guide](https://js2ts.com/typescript-utility-types)

---

## Zod Integration

```typescript
import { z } from "zod";

const UserSchema = z.object({
  id: z.number(),
  name: z.string().min(1),
  email: z.string().email(),
  role: z.enum(["admin", "user"]),
});

type User = z.infer<typeof UserSchema>;

const user = UserSchema.parse(apiResponse);         // throws if invalid
const result = UserSchema.safeParse(apiResponse);   // { success, data/error }
```

---

## ESLint + TypeScript

```bash
npm install --save-dev @typescript-eslint/parser @typescript-eslint/eslint-plugin
```

`.eslintrc.json`:

```json
{
  "parser": "@typescript-eslint/parser",
  "plugins": ["@typescript-eslint"],
  "extends": ["eslint:recommended", "plugin:@typescript-eslint/recommended"],
  "rules": {
    "@typescript-eslint/no-explicit-any": "warn",
    "@typescript-eslint/no-unused-vars": "error"
  }
}
```

---

## AI-Assisted Conversion

For large files, use AI to add types automatically:

**[js2ts.com](https://js2ts.com)** — paste any JavaScript function, class, or React component and get typed TypeScript back in seconds.

| Tool | URL |
|------|-----|
| JS → TypeScript | [js2ts.com](https://js2ts.com) |
| JSON → TypeScript interfaces | [js2ts.com/json-to-typescript](https://js2ts.com/json-to-typescript) |
| CSS → Tailwind | [js2ts.com/css-to-tailwind](https://js2ts.com/css-to-tailwind) |
| HTML → JSX | [js2ts.com/html-to-jsx](https://js2ts.com/html-to-jsx) |
| JSON → Zod schema | [js2ts.com/json-to-zod](https://js2ts.com/json-to-zod) |

---

## Contributing

PRs welcome. Open an issue for missing error codes, wrong fixes, or additional patterns.

---

## License

MIT
