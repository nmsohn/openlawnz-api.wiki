# 🚀Getting Started

# Set up an environment

## ✔Prerequisites

- NodeJS
- Express
- Docker
- Postgresql:11.2

## 🔧Installation using Docker-compose

Copy `.env.sample` file

```
cp .env.sample .env
```

Fill the details in `.env` file

```
NODE_ENV=development
POSTGRES_DB=
PGADMIN_DEFAULT_EMAIL=
PGADMIN_DEFAULT_PASSWORD=
PGDATA=/tmp
DATABASE_HOSTNAME=
POSTGRES_USER=postgres
POSTGRES_PASSWORD=
POSTGRES_PORT=
```

Run via `docker-compose.yml` to create containers

```
version: "3"
services:
  app:
    image: node:alpine
    working_dir: # add working directory ex) /openlawnz/app
    # build: ./build
    depends_on:
      - postgres
    environment:
      - NODE_ENV=${NODE_ENV}
    ports:
      - "4000:4000"
    command: npm run dev
    volumes:
      - .:/openlawnz/app/

  postgres:
    image: postgres:11.2-alpine
    ports:
      - "5432:5432"
    restart: unless-stopped
    volumes:
      - pg-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
      - PGDATA=${PGDATA}
  pgadmin:
    container_name: pgadmin
    image: dpage/pgadmin4
    restart: unless-stopped
    ports:
      - "8088:80"
    environment:
      - PGADMIN_DEFAULT_EMAIL=${PGADMIN_DEFAULT_EMAIL}
      - PGADMIN_DEFAULT_PASSWORD=${PGADMIN_DEFAULT_PASSWORD}
volumes:
  pg-data:
    driver: local
    driver_opts:
      type: none
      device: #add data location
      o: bind
```

Run the `docker-compose.yml`

```
docker-compose up
```

## ♻Restore DB

Find a postgresql docker container id and open the container

```
docker ps -a

docker exec -it [container-name/id] bash
```

Once you open the bash, use `pg_restore` to restore sql dump file

```
bash-4.4#: pg_restore -U postgres -d [db-name] /var/lib/postgresql/data/data-2019-09-06-POSTGRES.sql
```

You may see the following error:

```
pg_restore: [archiver (db)] Error while PROCESSING TOC:
pg_restore: [archiver (db)] Error from TOC entry 10; 2615 24576 SCHEMA cases postgres
```

This error can be ignored for now

Now open the database using psql

```
bash-4.4#: psql -U postgres -d [db-name]
```

To see the tables, type the command below:

```
[db-name]=# \dt *.*
```

Now you will be able to see all tables in the database🎉