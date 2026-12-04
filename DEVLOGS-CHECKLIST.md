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
    ~~- returns `200` status ok~~
    ~~- gives token/cookie with `httpOnly`~~
    - /me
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

### Completed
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

`/login`
`POST` `/api/auth/login`
- router: attached validate body and post
    - .post
    - `validateBody(loginSchema)`
- **testing**
  -  Success cases:
        - returns `200 ok` 
        - cookie has `httpOnly`


`/logout`
`POST` `/api/auth/logout`
- router:
    - .post

- **testing**
    - Success cases:
        - returns `200 ok`
        - removes `cookie`




---
Note: When running against the database, it requires the `display_name` so i changed the access schema to auto include it.


---
## 12/4/26
SERVER 12/4/26