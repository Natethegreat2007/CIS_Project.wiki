# Setup Guide
## Tourist Tome — Local Development Setup
 
---
 
**📋 Project** — [Home](Home) · [Project Charter](Project-Charter) · [Assignment Specification](Assignment-Specification)<br>
**📐 Planning** — [Project Planning](Project-Planning) · [Requirements Gathering](Requirements-Gathering)<br>
**🎨 Design** — [Design Document](Design-Document) · [Database Design](Database-Design) · [Architecture](Architecture-Design) · [UI Design](UI-Design)<br>
**⚙️ Backend** — [API Contract](API-Contract) · [Role Views Spec](Role-Views-Spec)<br>
**🚀 Dev** — [Setup Guide](Setup-Guide) · [Contributing](Contributing)<br>
 
---
 
## Prerequisites
 
Make sure you have all of these installed before starting:
 
| Tool | Version | Download |
|---|---|---|
| Node.js | v20+ | nodejs.org |
| MySQL | v8.0+ | mysql.com |
| Git | Latest | git-scm.com |
| npm | v10+ | comes with Node |
 
Verify your installs:
```bash
node --version
npm --version
mysql --version
git --version
```
 
---
 
## First Time Setup
 
### 1. Clone the Repository
 
```bash
git clone https://github.com/yourrepo/tourist-tome
cd CISPROJECT
```
 
### 2. Install Dependencies
 
```bash
npm install
```
 
### 3. Set Up Environment Variables
 
```bash
cp .env.example .env
```
 
Open `.env` and fill in your values:
 
```
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASS=yourpassword
DB_NAME=touristtome
JWT_SECRET=anylongrandomstringhere
PORT=3000
```
 
> Never commit `.env` — it is already in `.gitignore`
 
### 4. Set Up the Database
 
Start MySQL if it isn't running:
 
```bash
# Windows
net start mysql
 
# Mac
brew services start mysql
 
# Linux
sudo systemctl start mysql
```
 
Create the database and run the schema:
 
```bash
mysql -u root -p -e "CREATE DATABASE touristtome;"
mysql -u root -p touristtome < database/schema.sql
mysql -u root -p touristtome < database/seed.sql
```
 
### 5. Run the Development Server
 
```bash
npm run dev
```
 
You should see:
```
Tourist Tome API running on port 3000
```
 
Test it:
```bash
curl http://localhost:3000/api/test
# { "message": "Tourist Tome API is alive" }
```
 
---
 
## After Every Pull
 
```bash
git pull origin refactor
npm install       # run every time — safe even if nothing changed
npm run dev
```
 
---
 
## Available Scripts
 
| Command | What it does |
|---|---|
| `npm run dev` | Runs TypeScript server directly via ts-node (development) |
| `npm run build` | Compiles TypeScript to `dist/` (production) |
| `npm start` | Runs compiled output from `dist/` (production) |
 
---
 
## Testing Endpoints
 
Import the Postman collection from `/postman/` and use these demo accounts:
 
```
Admin:    admin@touristtome.bz    / admin123
Operator: operator@touristtome.bz / operator123
Tourist:  tourist@touristtome.bz  / tourist123
```
 
Test the auth flow:
```
POST http://localhost:3000/api/auth/login
Body: { "email": "tourist@touristtome.bz", "password": "tourist123" }
```
 
Copy the token from the response and add it to your Postman headers:
```
Authorization: Bearer <token>
```
 
---
 
## Connecting WebStorm to the Database
 
1. Open **Database** panel — `View → Tool Windows → Database`
2. Click **+** → Data Source → MySQL
3. Fill in:
   ```
   Host:     localhost
   Port:     3306
   Database: touristtome
   User:     root
   Password: yourpassword
   ```
4. Click **Download missing driver files** if prompted
5. Click **Test Connection** — should say Successful
 
---
 
## Common Issues
 
**`Cannot find module 'dotenv'` or similar**
```bash
npm install
```
 
**`Communications link failure` in WebStorm**
MySQL isn't running. Start it:
```bash
# Windows
net start mysql
```
 
**`Access denied for user`**
Wrong password in `.env`. Double check `DB_PASS` matches your MySQL root password.
 
**`Unknown database touristtome`**
Database wasn't created. Run:
```bash
mysql -u root -p -e "CREATE DATABASE touristtome;"
mysql -u root -p touristtome < database/schema.sql
```
 
**TypeScript errors in WebStorm**
Make sure `tsconfig.json` exists in the project root. If WebStorm still complains:
`File → Invalidate Caches → Invalidate and Restart`
 
**Port 3000 already in use**
Something else is running on 3000. Either kill it or change `PORT` in your `.env` to `3001`.