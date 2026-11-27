
# Getting Started
```bash
npm add pg && npm add -D node-pg-migrate

```
- Default migrations folder: 
`./migrations`, 
- relative to wherever you run `npm run migrate` from (the repo root, in this project).
- so do it in 
## Typescript
- Add a script to the `package.json`

```Javascript
{
  "scripts": {
    // ..
    "migrate": "node-pg-migrate", 
  },
}
```

### Usage
npm run migrate create my-migration -j ts

**run**
npm run migrate up



### Typescript example
```TS
import type { MigrationBuilder } from 'node-pg-migrate';

export async function up(pgm: MigrationBuilder): Promise<void> {
  pgm.createTable('users', {
    id: 'id',
    email: { type: 'text', notNull: true, unique: true },
    createdAt: {
      type: 'timestamptz',
      notNull: true,
      default: pgm.func('now()'),
    },
  });
  pgm.createIndex('users', 'createdAt');
}

export async function down(pgm: MigrationBuilder): Promise<void> {
  pgm.dropTable('users');
}
```
### SQL Equivilent
```SQL
CREATE TABLE "users" (
  "id" serial PRIMARY KEY,
  "email" text UNIQUE NOT NULL,
  "createdAt" timestamptz DEFAULT now() NOT NULL
);
CREATE INDEX "users_createdAt_index" ON "users" ("createdAt");
```