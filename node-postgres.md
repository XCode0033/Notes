
```bash
npm install pg
npm install -D @types/pg
npm install dotenv
```

# Getting Started
## Start
```TS
import {Client} from 'pg'
const client = await new Client().connect()

const res = await client.query('SELECT $1::text as message', ['Hello world!'])
console.log(res.rows[0].message) // hello world!
await client.end()
```

## Error Handling
```TS
try {
  const res = await client.query('SELECT $1::text as message', ['Hello world!'])
  console.log(res.rows[0].message) // Hello world!
} catch (err) {
  console.error(err)
} finally {
  await client.end()
}
```
## Pooling
```TS
import { Pool } from 'pg'
const pool = new Pool({connectionString: process.env.DATABASE_URL})
const res = await pool.query('SELECT $1::text as message', ['Hello world!'])
console.log(res.rows[0].message) // Hello world!
```
--- End of getting started ---
MY SETUP-----------------------
## Steps
### Setting up .env

```bash
npm install pg
npm install -D @types/pg
npm install dotenv
```

`config/db.ts`
1. `dotenv` loaded before anything database runs
```bash
DATABASE_URL=postgres://xavier@localhost:5432/appname
```
`src/server/index.ts`
```TS
import dotenv from 'dotenv';
dotenv.config();
```

### Establishing db connection
1. SSL for non-local connections (matters for RDS) and connectionstring

```TS
export const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: false } : false,
});
```
Because the set up is built around having a DBURL new pool needs to have it passed specifically. Otherwise it'll silently connect using whatever stray `PG*` vars there are or just straight fail.

2. Error handler on the pool.
```TS
pool.on('error', (err) => {
  console.error('Unexpected error on idle client', err);
});
```


3. Gracefull shutdown
```TS
process.on('SIGINT', async () => {
  await pool.end();
  process.exit(0);
});

process.on('SIGTERM', async () => {
  await pool.end();
  process.exit(0);
});
```
----