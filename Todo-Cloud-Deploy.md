# Cloud Deployment (one-time setup)

Sets up the server and database from scratch. Only needed once, or if the EC2 / RDS is ever rebuilt.
For routine updates after this, use `API-Deploy.md`.

**Before every command: which machine am I on?**
- Mac prompt: `xavier@Mac`
- EC2 prompt: `ubuntu@ip-172-31-14-70`
- CloudShell prompt: `~ $` (this is NOT the EC2)

---

## 0. Prerequisites (AWS console, already done)

These were done by clicking in the console. Listed so a rebuild knows what has to exist first.

- EC2 instance (Ubuntu) with a security group (`web-sg`)
- Elastic IP allocated and attached to the instance
- RDS Postgres instance with its own security group (step 4)
- Connect via: EC2 console → Instances → select → **Connect** → **EC2 Instance Connect**

---

## 1. Check the machine (on EC2)

Confirm the Elastic IP is attached. The IP printed should match the Elastic IP in the console.
```bash
curl -s https://checkip.amazonaws.com
```

See what's already installed and how much disk is free.
```bash
node -v
git --version
ps aux | grep node
ls ~
df -h /
```

### 1A. Install Node (if `node -v` fails)
Uses NodeSource's official install method.
```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
node -v
```

---

## 2. Get the code (on EC2)

```bash
git clone https://github.com/XCode0033/TodoList.git
cd ~/TodoList/server
ls
```

---

## 3. Smoke test the server (on EC2)

Test with a route that doesn't touch Postgres, so a failure means the app, not the database.

### 3A. Install and build
```bash
npm ci
npm run build
```
- `npm ci`: installs exactly what `package-lock.json` says
- `npm run build`: compiles TypeScript into `dist/`, which is what actually runs

### 3B. Create a minimal `.env` with just the port
```bash
echo "PORT=8003" > .env
```
Note: `>` **overwrites** the whole file.

### 3C. Start it
```bash
npm start
```

### 3D. Check it (second EC2 terminal tab)
```bash
curl -s localhost:8003/api/health
```
Expect `{"status":"ok"}`. Then stop the server in the first tab with **Ctrl+C**.

---

## 4. Run it under systemd (on EC2)

Without this, the server only runs while the terminal tab is open, and won't come back after a crash or reboot. systemd is Ubuntu's built-in process manager.

### 4A. Check where node lives
```bash
which node
```
Expected: `/usr/bin/node`. If different, use that path in `ExecStart` below.

### 4B. Create the service file
```bash
sudo tee /etc/systemd/system/todolist.service > /dev/null <<'EOF'
[Unit]
Description=TodoList API
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/TodoList/server
ExecStart=/usr/bin/node dist/index.js
Restart=always
RestartSec=5
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
EOF
```

Key lines:
- `WorkingDirectory`: makes `.env` load, since dotenv reads it from the current directory
- `Restart=always`: brings it back after a crash
- `Environment=NODE_ENV=production`: production mode (turns on the cookie's `secure` flag)
- `WantedBy=multi-user.target`: makes it start on boot

### 4C. Start it and turn on start-at-boot
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now todolist
sudo systemctl status todolist
```
Expect **active (running)**. Press `q` to exit the status view.

**— Express is running —**

---

## 5. Connect RDS

Test the connection before the app is involved, so a failure is clearly a network problem, not a code problem.

### 5A. Security group (AWS console)
Give the database its own security group. Inbound rule: **PostgreSQL, port 5432, source = `web-sg`** (the EC2's security group), instead of an IP address. Only the EC2 can reach the database.

### 5B. Can the EC2 reach the database? (on EC2)
```bash
nc -zv todolist.ctamkqmeovve.us-east-2.rds.amazonaws.com 5432
```
Expect "succeeded". A timeout means a security group problem.

### 5C. Install the Postgres client (on EC2)
```bash
sudo apt-get update && sudo apt-get install -y postgresql-client
```

### 5D. Create the `todolist` database (on EC2)
Connects to the default `postgres` database to create ours. It asks for the master password.
```bash
psql "host=todolist.ctamkqmeovve.us-east-2.rds.amazonaws.com port=5432 dbname=postgres user=MasterTodo sslmode=require" -c "CREATE DATABASE todolist;"
```

### 5E. Check you can connect to it (on EC2)
```bash
psql "host=todolist.ctamkqmeovve.us-east-2.rds.amazonaws.com port=5432 dbname=todolist user=MasterTodo sslmode=require"
```
Type `\q` to exit.

---

## 6. Connect the app to RDS

### 6A. TLS support in the code (Mac, VS Code, already in the repo)
RDS only accepts encrypted connections. `server/src/config/db.ts`:
```ts
import { readFileSync } from 'node:fs'
import { Pool } from 'pg'

const caPath = process.env.DB_SSL_CA_PATH

export const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: caPath ? { ca: readFileSync(caPath, 'utf8') } : undefined,
})
```
If this ever had to be redone: check with `cd server && npx tsc --noEmit`, then commit and push.

### 6B. Get the new code and Amazon's certificate bundle (on EC2)
```bash
cd ~/TodoList/server && git pull
curl -o ~/rds-global-bundle.pem https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
grep -c "BEGIN CERTIFICATE" ~/rds-global-bundle.pem
```
The `grep` should print a number above 0 (the file has certificates in it).

### 6C. Write the production `.env` (on EC2)
Asks for the password without showing it or saving it in the shell history.
```bash
read -rs -p "DB password: " PW && printf 'PORT=8003\nDATABASE_URL=postgres://MasterTodo:%s@todolist.ctamkqmeovve.us-east-2.rds.amazonaws.com:5432/todolist\nDB_SSL_CA_PATH=/home/ubuntu/rds-global-bundle.pem\n' "$PW" > .env; unset PW
```
**Warning:** `>` overwrites `.env`. Running this again later would wipe `JWT_SECRET` (step 6D). Re-add it afterwards, or edit with `nano .env` instead.

### 6D. Add the JWT secret (on EC2)
Generate a fresh one on the server. Never paste it anywhere else.
```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
nano .env
```
Add `JWT_SECRET=<the value>`. Save: **Ctrl+O**, **Enter**. Exit: **Ctrl+X**.

### 6E. Lock it down
Only your user can read it.
```bash
chmod 600 .env
```

### 6F. Create the tables (on EC2)
The migrate tool doesn't use `db.ts`, so it needs the TLS settings passed in.
```bash
PGSSLMODE=require NODE_EXTRA_CA_CERTS=/home/ubuntu/rds-global-bundle.pem npm run migrate:up
```
Expect "Migrations complete!".

### 6G. Rebuild and restart
Migrate first, then restart, so the new code never runs against old tables.
```bash
npm run build && sudo systemctl restart todolist
sudo systemctl status todolist --no-pager
```

### 6H. Prove it works
```bash
curl -s localhost:8003/api/health
curl -s localhost:8003/api/todos
```
Expect `{"status":"ok"}`, then a 401 `{"error":"Not logged in. No token."}` (todos need a login).

If anything errors, check the logs:
```bash
sudo journalctl -u todolist -n 20 --no-pager
```

---

## Mistakes I've made
1. Using CloudShell (`~ $`) instead of the EC2 console
2. Running `nano` with no file name, instead of `nano .env`
3. Typing placeholders literally (`<service name>`, `/path/from/grep`). Anything in `<brackets>` or that looks made up is a slot to fill in.
4. Typing a URL (`/api/health`) into the terminal. URLs go in the browser, or after `curl`.
