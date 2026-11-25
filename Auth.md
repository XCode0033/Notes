# Authentication and Authorization



## JWT - JsonWebToken

### JWT token verification process

1. 

```TS
jwt.sign(payload, secret, options)
```
- Payload: an object with the data you want inside the token.
- Secret: The string used to sign it(the `JWT_SECRET`).
- Options: settings, mainly `expiresIn`.
- Returns: The token, a long string.


**Example**

Inside a handler, after the member is verified:
``` TS
---- // Place outside of the controller so it's easier to see if its an error
const LIBRARY_SECRET = process.env.LIBRARY_SECRET
if(!LIBRARY_SECRET) {
    throw new Error('LIBRARY_SECRET is not set')
}
----

const token = jwt.sign({memberId: member.id}, LIBRARY_SECRET, {expiresIn: '7d'})

res.cookie('card', token, {
    httpOnly:true,
    secure:process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 7 * 24 * 60 * 60 * 1000,
})

res.status(200).json({member: {id: member.id, name: member.name }, token})
```

- Goes in login
- `card` is the cookie name, it can be whatever I want.
- Place in login after everything since it only works if everythings good.