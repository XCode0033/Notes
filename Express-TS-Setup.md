# Express + TypeScript setup — bugs I hit and why

## Project layout gotcha: tsconfig location is relative
If `tsconfig.json` lives at the repo root but your source is in `server/src/`,
`"include": ["src"]` and `"rootDir": "./src"` point at a `./src` that doesn't
exist at the root — tsc compiles nothing (or errors).

**Fix:** move `tsconfig.json` *into* `server/` so its relative paths
(`./src`, `./dist`) resolve against `server/src` and `server/dist`.
Then every tsc invocation from the repo root needs `-p server/tsconfig.json`.

Also remember: `outDir` is relative to the tsconfig that's doing the
compiling, not the cwd you ran the command from. So output lands in
`server/dist/`, not a root-level `dist/` — any script that runs the compiled
file (`nodemon`, `node dist/index.js`) has to point at `server/dist/index.js`.

## Missing devDependencies
`tsc` won't run at all without `typescript` installed, and you'll get type
errors on Node globals (`process`, etc.) without `@types/node`.
```bash
npm install -D typescript @types/node
```
In `tsconfig.json`, set `"types": ["node"]` (not `"types": []`) so the
Node globals are actually picked up.

## Quoted-string script bug (no space = one argument)
```json
"dev": "concurrently\"npm:watch:ts\" \"npm:watch:node\""
```
Missing space after `concurrently` glues it to the first quoted string, so
the shell sees ONE argument (`concurrently"npm:watch:ts"`) instead of two
separate command strings. `concurrently` then has nothing valid to run.

**Fix:** always put a space between the command and each quoted arg:
```json
"dev": "concurrently \"npm:watch:ts\" \"npm:watch:node\""
```

## `app.listen()` missing the port
```ts
app.listen(() => { ... })   // bug — this makes the callback the "port"
```
Express happily accepts this without erroring, but it doesn't bind to the
port you think it does. Must be:
```ts
app.listen(PORT, () => { ... })
```

## Forgetting to export the app
If `app.ts` builds the Express app but never does `export default app`,
`index.ts`'s `import app from './app.js'` fails to type-check
(`Module has no default export`). Easy to miss since nothing *runs* wrong
until you try to import it elsewhere (like in Supertest later).

## Split `app.ts` / `index.ts`
Keep `app.ts` as just the Express app (routes, middleware, `export default app`)
with **no** `app.listen(...)` in it. `index.ts` is the only file that imports
`app` and calls `.listen()`. This is what lets Supertest import `app`
directly in tests without needing a real open port.

## Two dev-loop strategies
- `ts-node-dev --respawn --transpile-only` — one tool, fast restarts,
  skips full type-checking on every save.
- `tsc --watch` + `nodemon` (what I'm using) — two tools, recompiles with
  full type-checking, nodemon restarts node on the compiled output changing.
  Closer to the real `build`/`start` production path.

## Verifying it actually works
```bash
npm run build                 # tsc -p server/tsconfig.json
node server/dist/index.js     # should print "Server listening on http://localhost:<PORT>"
curl http://localhost:8004/health   # -> {"status":"ok"}
```
Then `npm run dev` should show both `watch:ts` and `watch:node` logs and
nodemon restarting on changes.
