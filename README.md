# Restaurant Database

[Leia em português](README.pt-BR.md)

A small PostgreSQL schema for restaurant reviews: two tables in the `avas` schema, sample data, and a trigger that renumbers review IDs after each delete. It was my first project with a relational database, made in pgAdmin 4. The table, column and comment text is in Portuguese.

## Entity diagram

The diagram follows `restaurant_database.sql` column by column. Every column is nullable except the primary keys, because the script declares no `NOT NULL`.

```mermaid
erDiagram
    RESTAURANTES {
        bigint id_r PK
        varchar nome "VARCHAR(50)"
        varchar local_ "VARCHAR(50), city"
        integer preco "price level"
    }
    AVALIACOES {
        bigint id_a PK
        bigint id_r FK "REFERENCES avas.RESTAURANTES(id_r)"
        varchar nome "VARCHAR(50), reviewer name"
        text avaliacao "review text"
        integer estrelas "stars"
    }
    RESTAURANTES |o--o{ AVALIACOES : "has reviews"
```

Both tables live in the `avas` schema (`avas.restaurantes`, `avas.avaliacoes`).

## What is in the repository

- `restaurant_database.sql`: creates schema `avas`, the two tables with their primary and foreign keys, 5 restaurants and 5 reviews as sample data, and the trigger function `atualizar_id_avaliacoes` with an `AFTER DELETE ... FOR EACH STATEMENT` trigger on `avas.AVALIACOES`. After a delete, the function rewrites every `id_a` so that they run `1..n` again.
- `test_restaurant.sql`: a manual script with two `SELECT`s, two `UPDATE`s and one `DELETE`. It has no assertions, so it is a demonstration, not a test.
- `restaurant_logic.pgerd`: an ERD model exported from a pgAdmin-style tool (JSON). It does **not** match the SQL. See "Limits".

## Example queries

Run on the sample data, right after `restaurant_database.sql`, before `test_restaurant.sql` changes the data. The results were produced by running the queries on PostgreSQL 16.4 (see "How it was verified").

Average rating and review count per restaurant:

```sql
SELECT r.nome, r.local_ AS cidade, r.preco, ROUND(AVG(a.estrelas), 1) AS media, COUNT(a.id_a) AS avaliacoes
FROM avas.RESTAURANTES r
LEFT JOIN avas.AVALIACOES a ON a.id_r = r.id_r
GROUP BY r.id_r, r.nome, r.local_, r.preco
ORDER BY media DESC NULLS LAST, r.id_r;
```

| nome        | cidade   | preco | media | avaliacoes |
|-------------|----------|-------|-------|------------|
| Outback     | Salvador | 5     | 5.0   | 1          |
| McDonalds   | Ilhéus   | 3     | 4.0   | 1          |
| LosPampas   | Ilhéus   | 4     | 4.0   | 2          |
| McDonalds   | Salvador | 3     | 3.0   | 1          |
| BurguerKing | Salvador | 3     | NULL  | 0          |

Reviews and average rating per city:

```sql
SELECT r.local_ AS cidade, COUNT(a.id_a) AS avaliacoes, ROUND(AVG(a.estrelas), 2) AS media
FROM avas.AVALIACOES a
JOIN avas.RESTAURANTES r ON r.id_r = a.id_r
GROUP BY r.local_
ORDER BY avaliacoes DESC, cidade;
```

| cidade   | avaliacoes | media |
|----------|------------|-------|
| Ilhéus   | 3          | 4.00  |
| Salvador | 2          | 4.00  |

Restaurants without any review:

```sql
SELECT r.id_r, r.nome, r.local_
FROM avas.RESTAURANTES r
WHERE NOT EXISTS (SELECT 1 FROM avas.AVALIACOES a WHERE a.id_r = r.id_r)
ORDER BY r.id_r;
```

| id_r | nome        | local_   |
|------|-------------|----------|
| 5    | BurguerKing | Salvador |

## How to run

With PostgreSQL 16 (or pgAdmin 4 Query Tool), in a database you can reset:

1. Run `restaurant_database.sql`.
2. Optionally run `test_restaurant.sql`. It changes data: it updates two rows and deletes review 3, after which the trigger renumbers the remaining reviews.

## How it was verified

- Run on PGlite 0.2.17 (PostgreSQL 16.4 compiled to WebAssembly, in memory, in a temporary folder outside this repository). Nothing was installed on the system.
- `restaurant_database.sql` runs without errors.
- `test_restaurant.sql` failed as originally written: `syntax error at or near "UPDATE"`. The two `UPDATE` lines had no terminating `;`. That is fixed in this branch in a separate commit.
- After the fix, each statement of `test_restaurant.sql` runs. The `DELETE` of `id_a = 3` renumbers the reviews: the trigger was also checked separately by deleting `id_a = 1`, which left `id_a` as `1..4`.
- Not verified: a real local PostgreSQL server and pgAdmin 4.

## Limits

- The trigger rewrites primary keys on every delete (one `UPDATE` per remaining review). Any external reference to `id_a` breaks. A sequence or identity column does not reuse IDs and is the usual choice.
- No `CHECK` on `estrelas` (no 1 to 5 range), no `NOT NULL` on the data columns, no unique key on restaurants, and no `ON DELETE` rule: deleting a restaurant with reviews fails.
- `test_restaurant.sql` is a demonstration script, not a test suite.
- `restaurant_logic.pgerd` disagrees with the SQL:
  - tables are in schema `public`, named `Restaurantes` and `Avaliacoes`, not `avas`;
  - the column is `local`, not `local_`;
  - `id_r(FK)` is flagged as a primary key in `Avaliacoes`, but its own constraint list only has `id_a`;
  - it marks every column `NOT NULL` and as identity, which the SQL does not do.
  The diagram above follows the SQL. The `.pgerd` file was left unchanged.
- The sample data includes first names of reviewers.
- License: **pending** (not chosen by the owner).

## Proposed repository metadata (not applied)

- Description: `PL/pgSQL restaurant review schema with sample data and a renumbering trigger`
- Topics: `postgresql`, `plpgsql`, `sql`, `database-schema`, `triggers`
