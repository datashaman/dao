# dao

A database model of cultivation systems, in the style of xianxia and progression fantasy, built with Laravel.

It describes a universe and the people in it:

- **Places:** universes, sectors, planets and regions
- **People:** races, bloodlines and titles
- **Progress:** professions and skills, each with levels
- **Things:** items, attributes and modifiers

There is no interface yet. The work so far is the schema, the Eloquent models, and a seeder that builds a random universe with generated place names.

## Setup

Requires PHP 8.3 or newer, Composer and MySQL.

```sh
composer install
cp .env.example .env
php artisan key:generate
```

Set the database connection in `.env`, then:

```sh
php artisan migrate --seed
```

`make fresh` drops every table and rebuilds them without sample data.

## Schema

[`docs/dbdiagram.txt`](docs/dbdiagram.txt) holds the schema in [dbdiagram.io](https://dbdiagram.io) format.
