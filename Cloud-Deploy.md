# Cloud Deployment Template (one-time setup)

Reusable setup for: **a Node/Express API on an Ubuntu EC2 + a Postgres database on RDS**.
For a real filled-in example, see `Todo-Cloud-Deploy.md`.

**Replace every `<...>` with the real value, brackets included.**
Example: `<SERVICE_NAME>` becomes `todolist`, not `<todolist>`.

---

## Variables (fill in once per project)

| Placeholder | Meaning | TodoList example |
|---|---|---|
| `<REPO_URL>` | GitHub clone URL | `https://github.com/XCode0033/TodoList.git` |
| `<REPO_FOLDER>` | folder git clone creates | `TodoList` |
| `<APP_FOLDER>` | folder with the server's package.json | `TodoList/server` |
| `<SERVICE_NAME>` | systemd service name (lowercase, no spaces) | `todolist` |
| `<SERVICE_DESCRIPTION>` | human-readable name | `TodoList API` |
| `<PORT>` | port the app listens on | `8003` |
| `<HEALTH_ROUTE>` | route that doesn't touch the database | `/api/health` |
| `<NODE_MAJOR>` | Node major version | `24` |
| `<RDS_ENDPOINT>` | RDS endpoint (RDS console → Connectivity) | `todolist.xxxx.us-east-2.rds.amazonaws.com` |
| `<DB_NAME>` | the app's database name | `todolist` |
| `<DB_USER>` | RDS master username | `MasterTodo` |
| `<WEB_SG>` | the EC2's security group | `web-sg` |

**Never in this table:** passwords, `JWT_SECRET`, or any other secret. Those are generated fresh per project and only ever typed on the server.

**Before every command: which machine am I on?**
- Mac prompt: `<you>@Mac`
- EC2 prompt: `ubuntu@ip-...`
- CloudShell prompt: `~ $` (this is NOT the EC2)

---

## 0. Prerequisites (AWS console)

- EC2 instance (**Ubuntu**) with a security group (`<WEB_SG>`)
- Elastic IP allocated and attached to the instance
- RDS Postgres instance with its own security group (step 5A)
- Connect via: EC2 console → Instances → select → **Connect** → **EC2 Instance Connect**

Not Ubuntu? Amazon Linux uses `ec2-user` instead of `ubuntu` and `dnf` instead of `apt-get`, so steps 1A, 4B and 5C change.

---

## 1. Check the machine (on EC2)

The IP printed should match the Elastic IP in the console.
```bash
curl -s https://checkip.amazonaws.com
```

```bash
node -v
git --version
ps aux | grep node
ls ~
df -h /
```

### 1A. Install Node (if `node -v` fails)
```bash
curl -fsSL https://deb.nodesource.com/setup_<NODE_MAJOR>.x | sudo -E bash -
sudo apt-get install -y nodejs
node -v
```

---

## 2. Get the code (on EC2)

```bash
git clone <REPO_URL>
cd ~/<APP_FOLDER>
ls
```

---

## 3. Smoke test the server (on EC2)

Use a route that doesn't touch the database, so a failure means the app, not the database.

### 3A. Install and build
```bash
npm ci
npm run build
```
- `npm ci`: installs exactly what `package-lock.json` says
- `npm run build`: compiles TypeScript into `dist/` (skip if the project isn't TypeScript)

### 3B. Minimal `.env`
```bash
echo "PORT=<PORT>" > .env
```
`>` **overwrites** the whole file.

### 3C. Start it
```bash
npm start
```

### 3D. Check it (second EC2 terminal tab)
```bash
curl -s localhost:<PORT><HEALTH_ROUTE>
```
Then stop the server in the first tab with **Ctrl+C**.

---

## 4. Run it under systemd (on EC2)

Keeps the app running after the terminal closes, after crashes, and after reboots.

### 4A. Where does node live?
```bash
which node
```
Use that path in `ExecStart` below (usually `/usr/bin/node`).

### 4B. Create the service file
```bash
sudo tee /etc/systemd/system/<SERVICE_NAME>.service > /dev/null <<'EOF'
[Unit]
Description=<SERVICE_DESCRIPTION>
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/<APP_FOLDER>
ExecStart=/usr/bin/node dist/index.js
Restart=always
RestartSec=5
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
EOF
```
- `WorkingDirectory`: dotenv reads `.env` from here
- `ExecStart`: the built entry file (check `"main"` / `"start"` in `package.json`)
- `Restart=always`: comes back after a crash
- `WantedBy=multi-user.target`: starts on boot

### 4C. Start it and enable start-at-boot
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now <SERVICE_NAME>
sudo systemctl status <SERVICE_NAME>
```
Expect **active (running)**. Press `q` to exit.

---

## 5. Connect RDS

Test the network before the app is involved.

### 5A. Security group (AWS console)
Database security group inbound rule: **PostgreSQL, 5432, source = `<WEB_SG>`**.

### 5B. Can the EC2 reach the database?
```bash
nc -zv <RDS_ENDPOINT> 5432
```
A timeout means a security group problem.

### 5C. Install the Postgres client
```bash
sudo apt-get update && sudo apt-get install -y postgresql-client
```

### 5D. Create the database
```bash
psql "host=<RDS_ENDPOINT> port=5432 dbname=postgres user=<DB_USER> sslmode=require" -c "CREATE DATABASE <DB_NAME>;"
```

### 5E. Check you can connect to it
```bash
psql "host=<RDS_ENDPOINT> port=5432 dbname=<DB_NAME> user=<DB_USER> sslmode=require"
```
Type `\q` to exit.

---

## 6. Connect the app to RDS

### 6A. TLS support in the code (in the repo)
The app's database pool must load the RDS certificate. Example (`src/config/db.ts`):
```ts
import { readFileSync } from 'node:fs'
import { Pool } from 'pg'

const caPath = process.env.DB_SSL_CA_PATH

export const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: caPath ? { ca: readFileSync(caPath, 'utf8') } : undefined,
})
```

### 6B. Get the code and Amazon's certificate bundle (on EC2)
```bash
cd ~/<APP_FOLDER> && git pull
curl -o ~/rds-global-bundle.pem https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
grep -c "BEGIN CERTIFICATE" ~/rds-global-bundle.pem
```
The `grep` should print a number above 0.

### 6C. Write the production `.env`
Asks for the password without showing it or saving it in history.
```bash
read -rs -p "DB password: " PW && printf 'PORT=<PORT>\nDATABASE_URL=postgres://<DB_USER>:%s@<RDS_ENDPOINT>:5432/<DB_NAME>\nDB_SSL_CA_PATH=/home/ubuntu/rds-global-bundle.pem\n' "$PW" > .env; unset PW
```
**Warning:** `>` overwrites `.env`. Re-add any other settings (step 6D) afterwards.

### 6D. Add app secrets (e.g. `JWT_SECRET`)
Generate on the server. Never paste it anywhere else.
```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
nano .env
```
Save: **Ctrl+O**, **Enter**. Exit: **Ctrl+X**.

### 6E. Lock it down
```bash
chmod 600 .env
```

### 6F. Run migrations (if the project uses node-pg-migrate)
The migrate tool doesn't use the app's pool, so pass the TLS settings in.
```bash
PGSSLMODE=require NODE_EXTRA_CA_CERTS=/home/ubuntu/rds-global-bundle.pem npm run migrate:up
```

### 6G. Rebuild and restart (migrate first, then restart)
```bash
npm run build && sudo systemctl restart <SERVICE_NAME>
sudo systemctl status <SERVICE_NAME> --no-pager
```

### 6H. Prove it works
```bash
curl -s localhost:<PORT><HEALTH_ROUTE>
```
Then try a route that reads from the database.

If anything errors:
```bash
sudo journalctl -u <SERVICE_NAME> -n 20 --no-pager
```

---

## Common mistakes
1. Using CloudShell (`~ $`) instead of the EC2
2. `nano` with no file name instead of `nano .env`
3. Typing placeholders literally (`<SERVICE_NAME>`)
4. Typing a URL into the terminal. URLs go in the browser, or after `curl`
5. Running a `> .env` command again and wiping secrets added later
