# Periodic Table Database

freeCodeCamp Relational Database certification project using Bash, PostgreSQL, and SQL.

The project fixes and normalizes a chemical elements database, then provides a Bash script that searches elements by atomic number, symbol, or name.

## Files

* `element.sh`: command-line script for querying element data
* `periodic_table.sql`: PostgreSQL database dump
* `fix_database.sql`: database migration used to normalize the original schema

## Usage

Restore the database:

```bash
psql -U postgres < periodic_table.sql
```

Run the script:

```bash
./element.sh 1
./element.sh H
./element.sh Hydrogen
```

Example output:

```text
The element with atomic number 1 is Hydrogen (H). It's a nonmetal, with a mass of 1.008 amu. Hydrogen has a melting point of -259.1 celsius and a boiling point of -252.9 celsius.
```
