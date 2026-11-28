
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
DON'T FORGET TO ADD `DOWN`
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

# Flow

1. Create: run from the repo root (`package.json` lives there, so that's where npm resolves paths from)
    - npm run migrate create my-migration -j ts
    - Ex: npm run migrate create users -j ts

2. Run up 1 file | run every file not yet ran
    - `npm run migrate -- up 1` | `npm run migrate up`

3. Check the table or migration
    - `psql travelcoordinatordb -c "\dt"`

4. down undoes the last migration that ran
    - `npm run migrate -- down`


# Normal notes
- Don't forget to cascade things when necessary. When something is tied to other things and you want the all gone apon deletion of it. if user ID is deleted, have it cascade across everything else using it.

- `created_at` or similar
```TS
created_at: {            
    type: 'timestamptz',
    default: pgm.func('current_timestamp')
}
```

How to make composite keys

```TS
pgm.addConstraint('party_members', 'party_members_pkey', {
    primaryKey: ['party_id', 'user_id']
})
```
# IMPORTANT NOTES
1. Tables rely on each other, so create the base tables before the ones that require a key from them, like parties -> party_members , then to delete, reverse the order so party_members being deleted allows parties to be deleted since party_members requires parties key
    - **add the create tables in order if they rely on each other**
    - **add the drop tables in the opposite order if they rely on each other**
    - createTable(parties)->createTable(party_members)
    - dropTable(party_members) -> dropTable('parties')

To see specific tables columns/migrations
`psql travelcoordinatordb -c "\d users`

To see all tables
`psql travelcoordinatordb -c "\dt"`

from function (up & down): (make sure it's a new migration)
1. **Renaming a column** Always use both up and down, and inverse them. Think 'do and undo' feature.
  - `pgm.renameColumn('table', 'column', 'new column name)`
  ```TS
  export async function up(pgm: MigrationBuilder): Promise<void> {
    pgm.renameColumn('users', 'id', 'user_id');
  }

  export async function down(pg:MigrationBuilder):
  Promise<void> {
    pgm.renameColumn('users','user_id', 'id');
  }
  ```

2. To move a migration timestamp further in case i need to run things in a different order. 

```bash
mv migrations/1795820762060_parties.ts migrations/1795880000000_parties.ts
```