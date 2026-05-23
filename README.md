# A different Go `hello world` example.

## About

This is the minimal Golang example from the blog post [Just f***g use Go ](https://blainsmith.com/articles/just-fucking-use-go/) in runnable form (with any gaps filled in minimally).

The example isn't idiomatic or superbly structured. But it is really nice for showing beginners a short, readable example that brings into combination what makes Go great for servers: 

> Here's a CRUD route reading from ~~Postgres~~ SQLite and rendering HTML. The whole thing.
> Database, templates, and an HTTP handler in one screen. Request context wired through to the query so a closed connection cancels the SQL. No ORM, no DI container, no service layer, no controllers/ directory with seventeen abstract base classes. You can read it top to bottom and know exactly what it does.

## How to run

- install Go
- clone repo
- `go run .`
- open in browser: http://localhost:8080

## Credits

All credits go to Blain Smith, the author of the quoted [blogpost](https://blainsmith.com/articles/just-fucking-use-go/).