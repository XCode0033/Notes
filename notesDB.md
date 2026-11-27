# To set up and use the test DB


## To create a test db
### **Important notes:**

1. `import { pool } from '../src/config/db'` insert this line into any database backed file.

    `server/src/config/db.ts` itself (so this note doesn't assume a file that isn't shown anywhere — full working version, see `node-postgres.md` for why each piece is there):
    ```TS
    import { Pool } from 'pg'

    export const pool = new Pool({
      connectionString: process.env.DATABASE_URL,
      ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: false } : false,
    })

    pool.on('error', (err) => {
      console.error('Unexpected error on idle client', err)
    })

    process.on('SIGINT', async () => {
      await pool.end()
      process.exit(0)
    })

    process.on('SIGTERM', async () => {
      await pool.end()
      process.exit(0)
    })
    ```
    `dotenv.config()` must run before this file is ever imported (e.g. at the top of `index.ts`), since the `Pool` reads `process.env.DATABASE_URL` the moment it's constructed.

2. **any `.env` files need to be place in git ignore.**
    - `git check-ignore -v server/.env.test` to test if it worked
---

1. create the db 

    ` createdb todolist_test `

2. cd into the necessary files
   create it's db string 
    **ALL MUST BE IN ONE GO, NOT 2 SEPARATE 'ENTERS' BUTTON PRESSES.**

    `migrate:up` builds the structure and the tables come out empty.

    `DATABASE_URL=postgres://xavier@localhost:5432/todolist_test npm run migrate:up`


    check it
    `psql todolist_test -c "\dt"`



3. create env test file
    `.env.dbtest`, `.env.test` or `.env.testdb` pick whatever will be or already is the `dotenv.config({path: '&&&' }) ` in jest, **add it to .gitignore**

    `DATABASE_URL=postgres://xavier@localhost:5432/todolist_test`



## **in the jest setup file**
`server/tests/setup.ts`
1. import dotenv from 'dotenv'
    `dotenv.config({path: '.env.test' }) `

    `
    if (!process.env.DATABASE_URL?.includes('test')) {
  throw new Error('Refusing to run tests against a non-test database')
} `
    **use all lowercase letters and underscores to avoid case issues**



2. Add these lines to ` jest.config.js `

    don't change rootDir
    ` setupFiles: ['<rootDir>/tests/setup.ts'], `

    **runs relative to where you run npm test. so if it's server/ then run it there**
    Check it worked from the repo root
    `git check-ignore -v server/.env.test`

    run 
    `npm test`
    To see if it works, assuming there are preexsiting tests, otherwise write one.
## Notes
In the db backed test files, wipe the tables before each test so tests don't depend on each other.
` beforeEach(() => pool.query('TRUNCATE users RESTART IDENTITY CASCADE'))
afterAll(() => pool.end()) `


run the DB tests one file at a time
`"test": "jest --runInBand"`



## How it knows what migrations to target

1. ### The files: what *could* run

    `node-pg-migrate` looks in the `migrations/` folder (**its default, relative to where you run it.**) and sorts every file by the timestamp prefix in its name.


2. ### The database: what *already* ran
    The first time it connects to a database, it creates a small table called `pgmigrations`. Each time a migration succeeds, it inserts a row with that file's name. 

    You can view it:
    ` psql todolist -c "SELECT * FROM pgmigrations;" `

    **How up decides**

    files in migrations/   minus   names listed in pgmigrations   =   migrations to run

    It runs the leftovers, in order, and records each one when it finishes. That’s what “No migrations to run!” meant: every file was already listed in the dev DB’s `pgmigrations`.

## Why it matters for the test db

Which database it checks is decided by `DATABASE_URL`. Each url has its own `pgmigrations` table.

- ` todolist `(dev) says "all done"
- `todolist_test` is empty, so its `pgmigrations` table doesn't even exist yet until you first migrate. **The same command pointed at it will see every file as un-ran and will run them all.**


**This is why you never edit a migration that's been applied**

**The database only remebers file name and not contents** So it wouldn't rerun the edited file. Causing database drifting apart. **New change means new migration file**

`migrate:down` works the same, but it reverses the most recent entry in the `pgmigrations` list.

## **How to change the scheme *after* a migration has ran**
- Just add the changes in a separate migration file. This alters the schema while avoiding the previously mentioned issues. Shorter than copy pasting.
``` javascript
exports.up = (pgm) => {
  pgm.addColumn('todo', {
    user_id: { type: 'integer', references: 'users(user_id)', onDelete: 'CASCADE' },
  })
}

exports.down = (pgm) => {
  pgm.dropColumn('todo', 'user_id')
}

```
- **Remember to check the domino effect where needed.**




# Migration Process
**Important things to remember**

- Better to start tests as empty to have the most realistically accurate data unless i need something specific that's already in mine.

- Migrations change shape not data, use `pg_dump` to migrate the data itself

- Migrations only run **per database** so always remember to migrate when a change is made, don't wait if i intend to keep schemas in sync. Failure to do this results in schema data drifting apart. and tests becoming less reflective of reality. **Again this only pertains to shape and not data,ex. if i add a new column, i must do it on both unless it's genuinely not needed.**

### Create the database
1. ` createdb testdb `

2.  cd into neccesary folder
    1. Create Database url string while migrating up, all one line in console

    2. `DATABASE_URL=postgres://xavier@localhost:5432/testdb npm run migrate:up`

    3. verify using: `psql testdb -c "\dt"`

3.  Create the chosen .env file and add the databse url
    options: `.env.dbtest`, `.env.test` or `.env.testdb`
    1. `DATABASE_URL=postgres://xavier@localhost:5432/testdb`

### head to jest set up files

1. import dotenv from 'dotenv' and make sure it only looks at the testdb
    1. `dotenv.config({path: 'chosen env' }) `
        - The env file can have 3 differnet names, `.env.dbtest`, `.env.test` & `.env.testdb`. **Check what the above set up uses, stick with it and only that one**.

    2. `if (!process.env.DATABASE_URL?.includes('test')) {
  throw new Error('Refusing to run tests against a non-test database')
    }`
    **use all lowercase letters and underscores to avoid case issues**
    
2. Add this line to ` jest.config.js `


    ` setupFiles: ['server/tests/setup.ts'], `

    **This runs relative to where you run npm test. so for example run this from server/**


### Notes
In the db backed test files, wipe the tables before each test so tests don't depend on each other.
` beforeEach(() => pool.query('TRUNCATE users RESTART IDENTITY CASCADE'))
afterAll(() => pool.end()) `


run the DB tests one file at a time
`"test": "jest --runInBand"`

**end of testdb creation process**
---


