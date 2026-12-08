# Official start date Friday, November 27, 2026



## 11/27/2026
SERVER 11/27/26
I'm starting off by scaffolding `Express` + `Typecript`, `Zod`, `Postgres`, and `node-pg-migrate`

I will do zod after I set up Postgres and pg migrate.

**Todo:**
~~Set up pg migrate tables~~
Set up zod validation
**Completed**:
`Express`
`Typescript`
`Postgres`
`pg migrate: `

## Technical Decisions

1. users
    - password_hash nullable (for OAuth)
    

----
## 11/28/26
SERVER 11/28/26

Completed
- Users(completed)
- Parties(completed)
- Expenses(completed)
- Payments(completed)
**Migrations fully migrated**
Zod Validation
- Users(completed), user.schema.ts
- Parties(completed) parties.schema.ts
    - parties 
    - party_members
- Expenses (completed)
    - expenses
    - expense_splits
- Payments(completed)
**Zod validation prep fully completed**

### Technical Decisions
- `expense_amount` has default 0 to allow 0 as a placeholder.

- expenses uses `.int()` and sticks to 3 letter USD type codes

migrations: RAN
```bash
 3 | 1795816815442_users                           | 2026-11-27 17:34:21.150809
  4 | 1795878926438_users-id-column                 | 2026-11-28 10:28:01.949905
  5 | 1795879438505_user-displayname-drop-contraint | 2026-11-28 10:28:01.949905
  6 | 1795880000000_parties                         | 2026-11-28 10:28:01.949905
  7 | 1795882545104_expenses                        | 2026-11-28 12:21:03.360946

```

All migrations are up to date.

## 11/29/26
SERVER 11/29/26

TODO:
Install passport OAuth2
~~Install Bcrypt~~
install jwt
install passport-google-oauth20
**Auth**
- register
    - bcrypt hash
    - validateBody(registerSchema)
    
- login
    - bcrypt compare
    - sign
    - verify
- Jwt
    - verify
- OAuth
- logout
- Auth middleware

Dont forget to place infront of necessary routes
**AuthRoutes**
`/api/auth`:
- `/register`

   Tests:
    ~~- returns `201` successful register~~
   ~~ - follows `zod`~~
       ~~ - proper email~~
        ~~- min 8 max 72 password~~
    DB Tests:
   ~~ - creatable 201~~
    ~~- duplicate email returns `409`/`400`~~
    - 
- `/login/`

   Tests:
    - returns `200` status ok
    - gives token/cookie with `httpOnly`
    - reroutes user to `/me`
    (remember to use the agent.)
    - wrong email or non-existent password return `401`

- ` "/oauthroute" `
- `/me`

   Tests:
    - returns 200 ok
    - Only accessible with token/cookie
    
- `/logout`
   
   Tests:
    - Can no longer access `/me`
    - Removes cookie/token
    

currently
1. ~~- Building test db. <-->~~
2. ~~- Register schema <->~~
3. ~~- Build register/login schemas by using the email/password schemas.  before testing auth schemas.~~
4. ~~Working on register validation tests against db.~~

Completed: 
`/register` 
`POST` `/api/auth/register`
- router: attached validate body to router and .post
    - .post
    - validateBody(registerSchema)
- controller: password hashes successfully
    - Bcrypt
- testing
    - returns `201`
    - follows `zod` `registerSchema
    - refuses duplicate emails with `409`
    - works as shown above with the validateBody middleware

Note: When running against the database, it requires the `display_name` so i changed the access schema to auto include it.




---
11/30/26
SERVER 11/30/26

TODO:
Install passport OAuth2
install passport-google-oauth20
**Auth**
- login
    - bcrypt compare
    - sign
    - verify
- Jwt
    - verify
- OAuth
- logout
- Auth middleware

Dont forget to place infront of necessary routes
**AuthRoutes**
`/api/auth`:
- `/login/`
   Tests:
    - returns `200` status ok
    - gives token/cookie with `httpOnly`
    - reroutes user to `/me`
    (remember to use the agent.)
    - wrong email or non-existent password return `401`

- ` "/oauthroute" `
- `/me`

   Tests:
    - returns 200 ok
    - Only accessible with token/cookie
    
- `/logout`
   
   Tests:
    - Can no longer access `/me`
    - Removes cookie/token
    

---
12/1/26
SERVER 12/1/26

working on jwt
- ~~secret~~
- ~~sign~~
- ~~verify~~
- logout
- OAuth
Run tests 
 - check for cookie in headers
 - /me route that reads the cookie
 - logout clears cookie
 - further failure path testing for everythnig else cause i only tested success paths.



## Errors, what i got, what i thought and how i fixed it.
make sure login words match schema words. don't use password_attempt if the schema is password


---
12/2/26
SERVER 12/2/26

working on jwt
- ~~secret~~
- ~~sign~~
- ~~verify~~
- logout
- OAuth
Run tests 
 ~~- check for cookie in headers~~
 - /me route that reads the cookie
 - logout clears cookie
 - further failure path testing for everythnig else cause i only tested success paths.



## Errors, what i got, what i thought and how i fixed it.
make sure login words match schema words. don't use password_attempt if the schema is password


--- 
## 12/3/26
TODO:
~~Test logout cases~~
~~test register failure cases~~
test login failure cases



currently:
1. Testing logout success cases
    - returns `200 ok` 
    - revokes `cookie`



### Completed
1. Auth Testing
-   **Logout** (100%)
    - Success cases:
        - Returns `200`
        - Revokes `cookie`
    - Failure cases:
    None needed. logout removes the token regardless of presence.

- **Register**
    - Failure cases:
        - returns `409` duplicate email
        - returns `401` bad invalid body zod
    
- **Login**
    - Failure cases:
        - returns `400` for bad requests
        - returns `401` unauthorized with improper data


    


stuff:
I had orignially had the `logout` status code be `200 | 204` but because it doesn't work that way I just had it be `200` for consistency sake.

**Design**
Instead of making the logout check if there's a token before removing the cookie, it just does it indiscrimently since if there isn't a token then there's nothing to remove and if there's nothing to remove there's nothing to pay attention to.


---
## 12/4/26
SERVER 12/4/26