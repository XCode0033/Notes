

## Steps (installing + configuring Jest/Supertest in an ESM + TS project)

This project uses `"type": "module"` + TypeScript, and Jest doesn't understand either natively, so it needs a transformer (`ts-jest`) plus ESM-specific config.

1. **Install packages**
   ```bash
   npm install -D ts-jest @types/jest
   ```
   `jest` and `supertest`/`@types/supertest` were already installed earlier.

   Gotcha hit: `ts-jest`'s latest release only supports `typescript <7`. If `typescript` is already on `^7.x`, this install fails with an `ERESOLVE` peer-dependency error. Fix: pin `typescript` back to the latest `6.x` (`npm install -D typescript@6.0.3 ts-jest @types/jest`) rather than forcing with `--legacy-peer-deps`, since that would install an untested combo.

2. **Add a Jest config file** — must be `jest.config.cjs` (not `.js`), because the project's `"type": "module"` makes a plain `.js` file get parsed as ESM, and `module.exports` only works in CommonJS:
   ```js
   /** @type {import('jest').Config} */
   module.exports = {
     preset: 'ts-jest/presets/default-esm',
     extensionsToTreatAsEsm: ['.ts'],
     moduleNameMapper: {
       '^(\\.{1,2}/.*)\\.js$': '$1', // lets `import './foo.js'` resolve to `foo.ts` in source
     },
     transform: {
       '^.+\\.ts$': ['ts-jest', { useESM: true, tsconfig: 'server/tsconfig.json' }],
     },
     testEnvironment: 'node',
     rootDir: '.',
     testMatch: ['<rootDir>/server/tests/**/*.test.ts'],
   };
   ```

3. **Add the test script** to `package.json` — Jest's ESM support is still experimental and needs a Node flag:
   ```json
   "test": "NODE_OPTIONS=--experimental-vm-modules jest"
   ```

4. **Add `.env.test`** (gitignored, same as `.env`) with a separate test database URL:
   ```
   DATABASE_URL=postgres://xavier@localhost:5432/travelcoordinatordb_test
   ```
   Add `.env.test` to `.gitignore` right next to `.env`.

5. **Create the test database and run migrations against it** (separate from the dev db):
   ```bash
   createdb travelcoordinatordb_test
   DATABASE_URL=postgres://xavier@localhost:5432/travelcoordinatordb_test npm run migrate -- up
   ```
   Note the `--` before `up` — without it, npm may not pass `up` through correctly to the underlying script.

6. **Run `npm test`** to verify. If it reports "Your test suite must contain at least one test," that's a real test-file bug, not a config problem — it means `expect(...)` is sitting directly inside `describe(...)` with no `it()`/`test()` wrapping it, so Jest never registers an actual test. Every `expect` needs to be inside an `it(...)`/`test(...)` block.

---

`Describe` is **just the label**
using routes
the method inside of describe the `GET` is there to specify what method you're using and the route follows.

```bash
describe('GET /api/createPage')
```

`It` is the message you're using for yourself and whoever is reading. Like a name or describtion of sorts. specific to the specific test itself.
```bash
it('returns the exact JSON message')
```

It is then followed by awaiting the request from the corresponding file `app` (if files are split properly)
then uses whatever `.method` it's testing for with the route itself attached  
```bash
const res = await request(app).get('/api/createPage')
```


`expect` is whatever result's your expecting. making use of various methods to do so. this should be the last thing in the block at least at this stage.




it.skip('...') skips one test.
it.only('...') runs only that one.
npm test -- -t "name" runs only tests whose name matches.
In npm run test:watch, pressing p filters by filename and t filters by test name.



```TS
describe('POST /api/createTodo', () => { 
    it('getting a broken json body and returning a 404', async() => {
        const res = await request(app)
        .post('/api/createTodo') // does the posting to the route
        .set('Content-Type', 'application/json') // sets headers, is this the default or for a specific reason?
        .send('{"todo_title": broken') // sending a title in the expected format
        expect(res.status).toBe(400) // expecting status code of 400 assuming that the previous parts fit whatever needed criteria
    })
})
```


`

### Running tests

One file
npm test -- < test file name>

One test in one file

npm test -- < test file name > -t "< specific test name ">







## Ways to test

### 

input   = what the user would send
result  = the schema's verdict on it (and the cleaned version if it passed)

expect(result.success).toBe(true)   → the schema must accept it (REAL check)
if (result.success) { ... }         → "now that it's the success shape..." (for TypeScript)
   expect(result.data).toEqual(...) → the cleaned data must look like this (REAL check)

   
``` TS
describe('Valid register input', () => {
    it('Email returns trimmed and lowercase.', () => {
        const input = {email: ' Test@Example.COM', password: 'Minecraft123'}
        const result = registerSchema.safeParse(input)

        expect(result.success).toBe(true)
        if(result.success) {
            expect(result.data).toEqual({
                email: 'test@example.com',
                password: 'Minecraft123'
            })
        }

    })
}) ```

**To avoid having to eyeball if the token has been cleared by reading it, expect(cookies[0]).toMatch(/^token=;/)**
