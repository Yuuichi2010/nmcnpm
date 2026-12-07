# nmcnpm — Web Backend

A web backend built with Node.js and Express, backed by Microsoft SQL Server, with Passport.js authentication and Socket.IO realtime features. Pages are rendered server-side with express-handlebars (`.hbs` templates).

## Tech stack

- Node.js + Express 4
- Microsoft SQL Server (`mssql`, localhost:1433)
- Passport.js authentication with sessions
- Socket.IO realtime (chat)
- express-handlebars views, bcrypt, multer, nodemailer, dotenv

## Project structure

```
server.js            # Entry point: Express app + Socket.IO server (PORT env, default 3000)
dbconfig.js          # SQL Server connection config (DB_NAME, DB_USER, DB_PWD from .env)
modules/             # Passport setup, custom errors, helpers
routes_controller/   # Route handlers: account, products, cart, checkout, order, admin, bookseller, chat, ...
models/              # Data models
views/               # Handlebars templates (.hbs)
db/                  # Database scripts
image/               # Static images
```

## How to run

Requires Node.js and a SQL Server instance.

```bash
npm install
npm start
```

`npm start` runs `nodemon server.js` (see `package.json`). The server listens on `PORT` (default 3000): http://localhost:3000.

## Configuration

Configuration lives in `.env` (loaded by `dotenv` in `server.js`): `DB_NAME`, `DB_USER`, `DB_PWD` for the SQL Server connection, plus `PORT`. Never commit `.env` — it is covered by `.gitignore`.

















