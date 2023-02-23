# Local Setup

## MacOS

Make sure you have Homebrew installed:

- [Homebrew](https://brew.sh/)

Using Homebrew, install

- [nodenv](https://github.com/nodenv/nodenv)
- [postgres](https://wiki.postgresql.org/wiki/Homebrew)


Start Postgres14: 

```shell
brew services restart postgresql@14
```

clone repo

navigate into the repo's directory

copy .env.example into new .env file

```shell 
npm install
```

```shell
npm run db:create
```


## Windows

```shell
npm install --save-dev cross-env
```

Install

- [nodenv](https://github.com/nodenv/nodenv)
- [postgres](https://www.postgresql.org/download/windows/)

Start Postgres14 (https://tableplus.com/blog/2018/10/how-to-start-stop-restart-postgresql-server.html): 

```shell
pg_ctl -D "C:\Program Files\PostgreSQL\14\data" restart
```

clone repo

navigate into the repo's directory

copy .env.example into new .env file

```shell
npm run db:create
```