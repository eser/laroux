# laroux User Guide

**Welcome to laroux!** This guide will walk you through everything you need to
know to build modern web applications with React Server Components and Deno.

**Version**: 3.0 **Last Updated**: 2025-11-01

---

## Table of Contents

1. [What is laroux?](#what-is-larouxjs)
2. [Prerequisites](#prerequisites)
3. [Installation](#installation)
4. [Quick Start](#quick-start)
5. [Project Templates](#project-templates)
6. [Project Structure](#project-structure)
7. [Development Workflow](#development-workflow)
8. [Building Components](#building-components)
9. [Server Actions](#server-actions)
10. [Styling with Tailwind CSS](#styling-with-tailwind-css)
11. [Configuration](#configuration)
12. [Building for Production](#building-for-production)
13. [Deployment](#deployment)
14. [CLI Reference](#cli-reference)
15. [Troubleshooting](#troubleshooting)
16. [Examples](#examples)

---

## What is laroux?

laroux is a modern React Server Components framework built on Deno. It combines
the power of:

- **React Server Components (RSC)** - Zero client-side JavaScript by default
- **Deno Runtime** - Secure, modern TypeScript runtime
- **Tailwind CSS 4.0** - Utility-first styling
- **Server Actions** - Direct server interaction from client components
- **Hot Module Replacement** - Instant feedback during development

### Why laroux?

- **Zero Configuration** - Works out of the box, configure only when needed
- **TypeScript First** - Full TypeScript support with no setup
- **Modern Tooling** - Built on Deno's native bundler and runtime
- **Developer Experience** - Fast builds, instant HMR, helpful error messages
- **Production Ready** - Optimized builds with code splitting and minification

---

## Prerequisites

Before you begin, ensure you have:

1. **Deno** installed (v2.6 or later)
   ```bash
   # Install Deno (if not already installed)
   curl -fsSL https://deno.land/install.sh | sh

   # Verify installation
   deno --version
   ```

2. **eser** cli installed
   ```bash
   deno run -Ar jsr:@eser/cli install
   ```

3. **Basic knowledge of**:
   - React and JSX
   - TypeScript (optional but recommended)
   - Command line basics

---

## Installation

You'll need to clone the repository:

```bash
# Clone the repository
git clone https://github.com/eser/laroux.git
cd laroux
```

**Coming Soon**: Cloning templates via `eser` cli.

---

## Quick Start

Start the development server:

```bash
cd my-app
deno task dev
```

Your app will be running at `http://localhost:8000`!

---

## Project Structure

When you create a new laroux project, here's what you get:

```
my-app/
├── src/
│   ├── app/              # Your application components
│   │   └── app.tsx       # Main app component
│   └── styles/           # CSS files
│       └── global.css    # Global styles with Tailwind
├── public/               # Static assets
│   └── favicon.svg       # App favicon
├── dist/                 # Build output (generated)
├── package.json          # Dependencies and scripts
├── deno.json             # Deno configuration
├── tsconfig.json         # TypeScript configuration
├── .gitignore            # Git ignore rules
├── LICENSE               # Project license
└── README.md             # Project documentation
```

### Key Directories

- **`src/app/`** - Your React components (both server and client)
- **`src/styles/`** - CSS files, processed with Tailwind CSS
- **`public/`** - Static files (images, fonts, etc.) served directly
- **`dist/`** - Production build output (don't edit manually)

---

## Development Workflow

```bash
deno task dev                # Start dev server (port 8000)
deno task dev --port 3000    # Custom port
deno task dev --open         # Auto-open browser
deno task dev --no-hmr       # Disable HMR
```

The dev server watches `.tsx`, `.ts`, `.jsx`, `.js`, and `.css` files for
changes and automatically rebuilds with HMR.

---

## Building Components

### Server Components (Default)

By default, all components in laroux are **Server Components**. They run only on
the server and don't ship any JavaScript to the client.

```tsx
// src/app/greeting.tsx
// This is a Server Component (no "use client" directive)

export default function Greeting() {
  const serverTime = new Date().toISOString();

  return (
    <div>
      <h1>Hello from the Server!</h1>
      <p>Generated at: {serverTime}</p>
    </div>
  );
}
```

**Server Components can**:

- Access databases directly
- Read files from the filesystem
- Use server-only libraries
- Keep sensitive data on the server

**Server Components cannot**:

- Use React hooks (useState, useEffect, etc.)
- Handle browser events (onClick, onChange, etc.)
- Access browser APIs

### Client Components

Add `"use client"` at the top of your file to create a Client Component:

```tsx
// src/app/counter.tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

**Client Components can**:

- Use React hooks
- Handle user interactions
- Access browser APIs
- Manage client-side state

**Best Practice**: Use Server Components by default, add `"use client"` only
when needed.

### Composing Server and Client Components

You can mix server and client components:

```tsx
// src/app/app.tsx (Server Component)
import Counter from "./counter.tsx"; // Client Component
import Greeting from "./greeting.tsx"; // Server Component

export default function App() {
  return (
    <div>
      <Greeting />
      <Counter />
    </div>
  );
}
```

---

## Server Actions

Server Actions let you call server-side functions directly from client
components.

### Creating a Server Action

```tsx
// src/app/actions.ts
"use server";

export async function saveData(formData: FormData) {
  const name = formData.get("name") as string;

  // This runs on the server
  await database.users.create({ name });

  return { success: true };
}
```

### Using a Server Action

```tsx
// src/app/form.tsx
"use client";

import { saveData } from "./actions.ts";

export default function Form() {
  async function handleSubmit(formData: FormData) {
    const result = await saveData(formData);
    console.log(result); // { success: true }
  }

  return (
    <form action={handleSubmit}>
      <input name="name" required />
      <button type="submit">Save</button>
    </form>
  );
}
```

**Server Actions are perfect for**:

- Form submissions
- Database operations
- API calls
- File uploads
- Authentication

---

## Styling with Tailwind CSS

laroux includes **Tailwind CSS 4.0** with zero configuration.

### Using Tailwind Classes

```tsx
export default function Button() {
  return (
    <button className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">
      Click me
    </button>
  );
}
```

### Global Styles

Edit `src/styles/global.css`:

```css
/* src/styles/global.css */
@import "tailwindcss";

/* Custom global styles */
body {
  font-family: system-ui, sans-serif;
}
```

### Dark Mode

Tailwind's dark mode works out of the box:

```tsx
<div className="bg-white dark:bg-gray-900 text-black dark:text-white">
  <h1>Supports dark mode!</h1>
</div>;
```

### Custom Theme

Create a `tailwind.config.js` to customize:

```js
export default {
  theme: {
    extend: {
      colors: {
        brand: "#1e40af",
      },
    },
  },
};
```

---

## Configuration

laroux works with zero configuration. Customize via `laroux.config.ts`:

```typescript
import type { UserConfig } from "@eser/laroux-core/config/schema";

export default {
  port: 3000,
  server: { hmr: true, open: false },
  build: { minify: true, sourcemap: true },
  srcDir: "src",
  distDir: "dist",
  logLevel: "info", // trace | debug | info | warn | error
  alias: { "@components": "./src/components" },
} satisfies UserConfig;
```

CLI arguments override config: `eser laroux dev --port 3001 --no-hmr`

---

## Building for Production

```bash
deno task build           # Production build → dist/
deno task build --clean   # Clean before build
deno task build --analyze # Bundle size analysis
deno task serve           # Serve production build
```

---

## Deployment

```bash
# Deno Deploy
deno deploy
```

**Docker**:

```dockerfile
FROM denoland/deno:latest
WORKDIR /app
COPY . .
RUN deno task build
EXPOSE 8000
CMD ["deno", "task", "serve"]
```

---

## CLI Reference

Run this commands with `eser` cli:

| Command             | Options                                            |
| ------------------- | -------------------------------------------------- |
| `eser laroux init`  | `--template`, `--no-git`, `--no-install`           |
| `eser laroux dev`   | `--port`, `--no-hmr`, `--log-level`, `--open`      |
| `eser laroux build` | `--out-dir`, `--clean`, `--no-minify`, `--analyze` |
| `eser laroux serve` | `--port`, `--dist-dir`                             |

Run `eser laroux --help` for full details.

---

## Troubleshooting

| Problem             | Solution                                           |
| ------------------- | -------------------------------------------------- |
| Component not found | Ensure `"use client"` is first line; try `--clean` |
| Permission denied   | Run with `--allow-all` or specific permissions     |
| Port in use         | Use `--port 3001`                                  |
| HMR not working     | Hard refresh (Cmd+Shift+R), restart dev server     |
| Cannot find module  | Check import paths; run `deno cache --reload`      |
| Hydration mismatch  | Avoid `Math.random()`/`Date.now()` in render       |

---

## Resources

- [GitHub](https://github.com/eser/laroux) - Source code and issues
- [Deno](https://deno.land)
- [React Server Components](https://react.dev/reference/rsc/server-components)
- [Tailwind CSS](https://tailwindcss.com)
