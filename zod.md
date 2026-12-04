

### *requirements*
- Must enable **strict** mode in `tsconfig.json`
----


```bash
npm install zod
```

```TS
// In zod file
import * as z from "zod";

```
---

# Basic Usage

```TS
const Player = z.object({
    username:z.string(),
    xp:z.number()
})

```

### Parsing Data
- Given any Zod schema, use `.parse` to validate an input.

```TS
Player.parse({username: "billie", xp: 100})
// => returns {username: "billie", xp: 100}
```

*note*
if schema uses async, use `.parseAsync()`
```TS
await Player.parseAsync({username: "billie", xp:100})
```
---
### Handling Errors
- When validation fails, the `.parse()` will throw a `ZodError` instance with info about the issues.

```TS
try{
    Player.parse({username:42, xp:'100'})
}catch(error){
    if(errpr instanceof z.ZodError){
        error.issues;
        // what it shows
        /* [
      {
        expected: 'string',
        code: 'invalid_type',
        path: [ 'username' ],
        message: 'Invalid input: expected string, received number'
      },
      {
        expected: 'number',
        code: 'invalid_type',
        path: [ 'xp' ],
        message: 'Invalid input: expected number, received string'
      }
    ] */
    }
}
```

- To avoid a `try/catch ` block, you can use `.safeParse()` method to get a plan result object containing the successfully parsed data or `ZodError`.

```TS
const result = Player.safeParse({username: 42, xp:'100'})
if(!result.success){
    result.error // ZodError instance
}else {
    result.data; // {username: string; xp: number}
}
```
- Note: `await schema.safeParseAsync("hello");`
- Note: Collects every issue.

- When you only need to know whether data is valid and not if there's an error use `.validate()`. Returns a boolean, never builds an error, and acts as a type guard on the schemas input type.

```TS
Player.validate({username: "billie", xp: 100}) //true
Player.validate({username: 42, xp: "100"}) // false

```
Async: `.validateAsync()`
- **Note**: `validate()` stops at the first failure, not good for collecting issues. `.safeParse()` reports every issue.

### Customizing Errors
- Virtually every Zod API accepts an optional error message

```TS
z.string("Not a string!");
```
- Shows up as the `message` property of any validation issues that originate fro this schema

```TS
z.string("Not a string!").parse(12);
// ❌ throws ZodError {
//   issues: [
//     {
//       expected: 'string',
//       code: 'invalid_type',
//       path: [],
//       message: 'Not a string!'   <-- 👀 custom error message
//     }
//   ]
// }
```

- All `z` functions and schema methods accept custom errors 
```TS
z.string("Bad!");
z.string().min(5, "Too short!");
z.uuid("Bad UUID!");
z.iso.date("Bad date!");
z.array(z.string(), "Not an array!");
z.array(z.string()).min(5, "Too few items!");
z.set(z.string(), "Bad set!");
```

- You can also pass a params object with an `error` paremeter instead
```TS
z.string({ error: "Bad!" });
z.string().min(5, { error: "Too short!" });
z.uuid({ error: "Bad UUID!" });
z.iso.date({ error: "Bad date!" });
z.array(z.string(), { error: "Bad array!" });
z.array(z.string()).min(5, { error: "Too few items!" });
z.set(z.string(), { error: "Bad set!" });
```


-- End of basic usage --

---

# Defining Schemas 

## Primitives

```TS
import * as z from 'zod';

// primitive types
z.string();
z.number();
z.bigint();
z.boolean();
z.symbol();
z.undefined();
z.null();
```

## Coercion
- To coerce input data to the appropriate type, use `z.coerce` instead:

```TS
z.coerce.string();    // String(input)
z.coerce.number();    // Number(input)
z.coerce.boolean();   // Boolean(input)
z.coerce.bigint();    // BigInt(input)
```
- The coerced variant of these schemas attempts to convert the input value to the appropriate type.
```TS
const schema = z.coerce.string();
 
schema.parse("tuna");    // => "tuna"
schema.parse(42);        // => "42"
schema.parse(true);      // => "true"
schema.parse(null);      // => "null"
```
- The input type of these coerced schemas is unknown by default. To specify a more specific input type, pass a generic parameter:
```TS
const A = z.coerce.number();
type AInput = z.input<typeof A>; // => unknown
 
const B = z.coerce.number<number>();
type BInput = z.input<typeof B>; // => number
```
---


# Objects 
```TS
  // all properties are required by default
  const Person = z.object({
    name: z.string(),
    age: z.number(),
  });
 
  type Person = z.infer<typeof Person>;
  // => { name: string; age: number; }
  ```
  - By default, all properties are required, to make certain properties optionsal,
```TS
const Dog = z.object({
  name: z.string(),
  age: z.number().optional(),
});
 
Dog.parse({ name: "Yeller" }); // ✅
```