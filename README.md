# gausala_server-main

**Type:** Backend API server

## Tech stack

- bcrypt
- Express
- JWT auth
- Multer uploads
- PostgreSQL (pg)
- Winston logging
- dbmate migrations

## Project structure

```
db/
docs/
LICENSE
package-lock.json
package.json
README.md
src/
```

## Getting started

```bash
npm install
npm run dev
npm start
```

## Environment variables

Create a `.env` file (never commit it). Variables from `.env.example`:

- `NODE_ENV`
- `SERVICE_NAME`
- `SERVER_PORT`
- `JWT_SECRET`
- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `AWS_REGION`
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `CONSOLE_LOG_LEVEL`
- `FILE_LOG_LEVEL`
- `DATABASE_URL`

## License

Proprietary. Copyright (c) 2026 One-x-agency. All rights reserved. See [LICENSE](LICENSE).
