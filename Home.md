Welcome to the rippu.js wiki!

This document is constantly being updated.  
Requests should be sent to **issues**.

  

## How to use
No config.  

Init ink app.
```bash
{pkgmgr} create-ink-app my-app
deno run -Ar npm:create-ink-app my-app
```

```bash
{pkgmgr} install react ink
```

{pkgmgr} is npm, pnpm, yarn, or bun. (if you are using deno, you can rewrite `npm:react,npm:ink`)  
(if it occurs types error, you can install `@types/react,@types/ink`)

```bash
npx rippu add loading
pnpx rippu add loading
bunx rippu add loading
deno run -Ar npm:rippu add loading
```

OR

```bash
~ rippu add loading ./loading.tsx
~ rippu add loading ./loading.jsx
~ rippu ad logger ./components/my-logger.tsx
```

`./loading.tsx` is a path which put a component file.  
If you mark path at `./loading.jsx`, switch to jsx syntax.

## Components

See [https://github.com/EdamAme-x/rippu.js/tree/main/components](https://github.com/EdamAme-x/rippu.js/tree/main/components)

coming soon...