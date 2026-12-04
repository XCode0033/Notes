
1. Initialize + dependencies

npm init -y
npm install express
npm i --save-dev @types/express (because import wont allow it)
npm install -D nodemon concurrently

2. `tsconfig.json`

npx tsc --init

**Then edit key fields**
```TS 
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs", // <--- change to common
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true
  },
  "include": ["src"]
}

```


3. `src/app.ts` remove the listen from the express app to meke it testible tlater
``` TS
import express from "express";

const app = express();

app.use(express.json());

app.get("/api/health", (req, res) => {
  res.json({ status: "ok" });
});

export default app;
```

4. `src/index.ts` Entry point that actualy starts the server

``` TS
import app from "./app";

const PORT = process.env.PORT ?? 3000;

app.listen(PORT, () => {
  console.log(`Server listening on port ${PORT}`);
});
```

5. `package.json` scripts
``` TS
{
  "scripts": {
    "build": "tsc",
    "watch:ts": "tsc --watch",
    "watch:node": "nodemon dist/index.js",
    "dev": "concurrently \"npm:watch:ts\" \"npm:watch:node\""
  }
}
```

`nodemon.json` optional, otherwise just watches dist/
```TS
{
  "watch": ["dist"],
  "ext": "js"
}
```

6. run it with:
`npm run dev`