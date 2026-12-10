# Database setup

This folder contains the PostgreSQL scripts for Assessment Helper.

## Files

- schema.sql: Creates all 24 tables, constraints, and the professor
  evaluation interval function and trigger.
- checkDatabase.sql: Displays table names and column information.
- clear_data.sql: Deletes table data and resets identity counters
  while preserving the table definitions.

## Setup order

1. Connect to an empty PostgreSQL database.
2. Run schema.sql.
3. Load the sample data with `Scripts/load_seed_data.py`, which loads the
   CSV files in `Scripts/seed_data/`.
4. The seed loader automatically updates the ID counters after loading.
   If it cannot reset them because of insufficient permissions, it prints
   ALTER TABLE ... RESTART WITH commands. The table owner should run
   those exact commands after loading, before the app adds more data.
5. Run checkDatabase.sql to inspect the schema.

Do not rerun schema.sql on a database where these tables already exist.

## Resetting data

clear_data.sql deletes data. It is not part of normal setup.
Coordinate with the team before using it on the shared database.

## Migrations

- `migrations/20261030_alert_auto_resolution.sql`: Apply to an existing database
  to allow automatic alert resolution without attributing it to an AC member.
  New databases get this constraint from `schema.sql`.
- `migrations/20261104_app_admin.sql`: Apply to an existing database to add
  the `app_admin` table for admin logins. It is safe to run more than once.
  Uncomment and edit its example INSERT to add the first admin.
  New databases get this table from `schema.sql`.
- `migrations/20261119_allow_repair_after_missed_observation.sql`: Apply to an
  existing database so a sign-up can get a new observation after one is marked
  not completed. It replaces the one-observation-per-sign-up constraint with an
  index that allows one active observation per sign-up. It is safe to run more
  than once. New databases get this index from `schema.sql`.

## Connection details

Obtain database credentials privately from the database team.
Do not commit passwords, connection strings, or .env files.
