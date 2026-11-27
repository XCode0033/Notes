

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