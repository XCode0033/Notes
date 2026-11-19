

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