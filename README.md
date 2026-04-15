# Farmers Market DB

A **Java + SQL** starter project that defines and populates a farmers market database, then (optionally) connects via a small Java program to run queries against it.

## How it works

- `create_and_populate.sql` creates the schema and inserts sample data
- `app.properties` stores DB connection settings for the Java app
- `Main.java` is the entrypoint where JDBC code can load config and run queries

## Features

- database schema + seed data for a farmers market domain
- reproducible database setup via a single SQL script
- configurable connection settings via `app.properties`
- Java entrypoint for query demos / CLI workflows (JDBC)

## Tech

- Java (JDK 17+)
- SQL (database engine: PostgreSQL / MySQL / SQLite)
- JDBC (when `Main.java` is implemented)

## Quick start

1) Run the SQL script against your DB (example for Postgres):

```bash
createdb farmers_market
psql -d farmers_market -f create_and_populate.sql
```

2) Compile/run the Java entrypoint:

```bash
javac Main.java
java Main
```
