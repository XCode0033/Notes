# API-DEPLOYMENT

## Phase 1: On Mac, get the code to github


### 1. **Run the tests**
`npm test`

    - *why*: The server is about the run this code for real. Deploying only whats green means problems surface on Mac instead of production.

    - *check*:every suite says **PASS**


### 2. **Merge the branch into main and push**

```bash
git switch main
git merge < branch >
git push origin main
```
    - *why*: the EC2 doesn't get code from your Mac. It pulls from Github's `main`. **If it isn't pushed, the server can't see it**
    - Check: git status says "up to date with 'origin/main'".


## Phase 2: get onto the right machine (EC2)
1. check prompt says ubuntu@ip-####
2. **Go to the project**
    - cd ~/Todolist/server
    *why*:Git and npm work on whatever folder you're in
    **Check**: the prompt ends in ~/TodoList/server$




## Phase 3: one-time config (only when the app needs new settings)
1. **Edit the server's env file**
    - nano .env
    **why**: Env is ignore by git so you have to add them by hand
    **Check**:`grep < target > .env` shows the line, never paste the output anywhere
    ex: `grep JWT .env`


## Phase 4: update the app (every deploy)
1. **Pull, install, build**
`git pull && npm ci && npm run build`

*Why each*:
    - `git pull`: downloads code from github
    - `npm ci`: Installs exactly what `package-lock.json` says (not `npm install`), which can change versions
    - `npm run build`: Compiles Typescript into dist/, which is what the service actually runs.
    - `&&`: run the next step only if the previous one succeeded.

*Check*: no red `ERR` or `error TS` lines at the end.

2. **Migrate the production database**
    - PGSSLMODE=require NODE_EXTRA_CA_CERTS=/home/ubuntu/rds-global-bundle.pem npm run migrate:up

*Why*: new code expects the new table shape, so the database has to change before the new code starts. The two settings are needed because RDS only accepts encrypted connections, and the migrate tool doesn't use db.ts (where your app's TLS setup lives).
Check: "Migrations complete!" or "No migrations to run!".    

3. **Restart the service**
    - `sudo systemctl restart < app >`
    - `sudo systemctl status < app >`


## Phase 5: Verify in a browser

https:ec2dns/api/health
https:ec2dns/default page **IF DEFAULT PAGE IS PROTECTED, LIKE TODOS, EXPECT 401**

ex 
https://d1czobvdwx8b4f.cloudfront.net/api/health should show {"status":"ok"}
https://d1czobvdwx8b4f.cloudfront.net/api/todos should be a 401 (protection is live)



