# Installation
## Docker
3 ways: 
### 1. docker run: (recommended)
no need to clone the repo, just download [docker](https://docs.docker.com/get-started/get-docker/) and run: 
``` bash
docker run --name medialist -p 3000:3000 -e PORT=3000 -e DATABASE_PATH=db/sqlite.db -v medialist:/app/public/users -v medialist:/app/db khalidibnwalid/medialist
```
For a custom internal PORT change the -e PORT=NewPort

### docker-compose: 
#### 2. without cloning the repo: (recommended)
1. Create this `compose.yaml` file where you want the data files to be
```yaml
services:
  medialist:
    image: khalidibnwalid/medialist
    environment:
      DATABASE_PATH: db/sqlite.db
      PORT: 3000
    ports:
      - 3000:3000
    volumes:
      - ./data/users:/app/public/users
      - ./data:/app/db

```
2. run `docker compose up -d`
#### 3. local build:
1. Clone/Download the repository
2. Create `.env` file:
```
DATABASE_PATH=sqlite.db #db name
PORT=3000
```
or rename `.env.example` to `.env`

3. run `docker compose up -d`

## Manual
### Requirements:
- Node 20.9+

1. Create `.env` file:
```
DATABASE_PATH=sqlite.db #db name
PORT=3000
```
or rename `.env.example` to `.env`

2. run `npm install`

3. run `npm run build`

4. run `npm run start:migrate`