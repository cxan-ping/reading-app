# Reading App (working title)

A mobile web app (PWA) for tracking reading habits: log reading days, time sessions, save quotes and notes, share them with friends, and look back on what you read each month and year.

> **Status:** Planning / early development. Features below are planned and not yet implemented.

## Features

| Feature | Description |
|---|---|
| Reading calendar | Mark the days you read; see streaks and monthly activity |
| Reading timer | Time each reading session; sessions are saved per book |
| Quotes & notes | Type in quotes from a book and attach your own notes |
| Reflections | Write overall thoughts on a book after (or while) reading |
| Sharing | Share a quote or note with friends via link |
| Bookshelf | View books read this month / this year as a bookshelf |
| Book search | Search and add books using an external book search API |

## Data Model (draft)

```
USER            (user_id PK, nickname, created_at)
BOOK            (book_id PK, isbn UNIQUE, title, author, publisher, cover_url)
USER_BOOK       (user_book_id PK, user_id FK, book_id FK, status, started_at, finished_at)
                  status: WANT_TO_READ | READING | FINISHED | DROPPED
READING_SESSION (session_id PK, user_book_id FK, started_at, ended_at, duration_sec)
READING_DAY     (user_id FK, read_date, PK(user_id, read_date))
QUOTE           (quote_id PK, user_book_id FK, content, page, memo, created_at)
REFLECTION      (reflection_id PK, user_book_id FK, content, created_at, updated_at)
SHARE_LINK      (share_id PK, quote_id FK, token UNIQUE, expires_at, created_at)
```

### Key rules
- Book data is fetched from the search API and cached in `BOOK` by ISBN to avoid duplicates.
- A `READING_DAY` row is created when a session ends or the user checks the date manually.
- Bookshelf views are built from `USER_BOOK` where `status = FINISHED`, grouped by `finished_at` month/year.
- Share links are read-only and can expire; deleting a quote disables its link.

### Edge cases to handle
- Timer left running (app closed, browser killed): cap or prompt to confirm session length
- Sessions crossing midnight: decide which date counts as the reading day
- Book search API failure or missing ISBN: allow manual book entry
- Offline use (PWA): queue writes locally and sync when back online

## Tech Stack (planned)
- Frontend: PWA (mobile web)
- Backend / DB: TBD
- External: Book search API (TBD)

## Roadmap
- [ ] Data model and API spec
- [ ] Book search and personal library
- [ ] Reading timer and calendar
- [ ] Quotes, notes, and reflections
- [ ] Monthly / yearly bookshelf
- [ ] Link sharing
- [ ] Accounts and multi-user support

## Contributing
The project is in an early stage. Issues and suggestions are welcome.

## License
MIT
