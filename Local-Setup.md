# Local Setup

## MacOS

Make sure you have Homebrew installed:

- [Homebrew](https://brew.sh/)

Using Homebrew, install

- [nodenv](https://github.com/nodenv/nodenv)
- [postgres](https://wiki.postgresql.org/wiki/Homebrew)


Start Postgres14: 

```shell
$ brew services restart postgresql@14
```

clone repo

navigate into the repo's directory

copy .env.example into new .env file

```shell 
run $ npm install
```

```shell
run $ npm run db:create
```
