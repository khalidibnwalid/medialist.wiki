# Installation
## Docker
### docker-compose: (Recommended)
1. Create `.env` file:
```
DATABASE_PATH=sqlite.db #db name
PORT=3000
```
or just rename `.env.example` to `.env`
2. At the root dir, run `docker compose up -d`

### docker run:
[to be added]

## Local
[to be added]
### Requirements:
- Node 20.9+

### .env (optional)
```
DATABASE_PATH=db/sqlite.db
```

run `npm run start:migrate`