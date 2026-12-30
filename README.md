# Articles CLI

Command-line application for managing authors, magazines and articles using
Python and raw SQL with SQLite3. Built for the Phase 3 code challenge, it
demonstrates object-oriented design and custom ORM methods without an ORM
framework.

## Features

- Create and view authors, magazines and articles
- Articles link authors to magazines
- One-to-many relationships: an author writes many articles, a magazine holds many articles
- Relationship queries, such as all articles by an author or all contributors to a magazine
- Input validation on data entry
- Raw SQL queries issued directly against SQLite3
- Test coverage with pytest

## Stack

Python with SQLite3 and pytest. No ORM framework.

## Run locally

```bash
git clone https://github.com/Adrian-kip/phase-3-code-challenge.git
cd phase-3-code-challenge
```

Create the database schema:

```bash
sqlite3 articles.db < lib/db/schema.sql
```

Start the CLI:

```bash
python lib/cli.py
```

Run the tests:

```bash
pip install pytest
pytest
```
