# Node.js URL Shortener Interview Exercise

A minimal Node.js and Express starter for a backend interview. The health check
is provided; implementing the URL-shortening API is the candidate's task.

## Run locally

Requires Node.js 18 or newer.

```sh
npm install
npm run dev
```

The starter listens on port `3000` by default. Set `PORT` to use another port.
Run the included smoke test with `npm test`.

## Candidate task

Suggested time: **60 minutes**.

Implement a small HTTP API that accepts long URLs, creates short codes, and
redirects visitors to the original URLs.

### Requirements

1. **Create a short link**
   - `POST /api/links` accepts JSON in the form `{ "url": "https://example.com/path" }`.
   - Validate that the URL is absolute and uses `http` or `https`.
   - On success, respond with `201 Created` and JSON containing the generated
     code and original URL, for example:
     `{ "code": "a1b2c3", "url": "https://example.com/path" }`.
   - Generate URL-safe codes and ensure a code collision never overwrites an
     existing link.
   - Return `400 Bad Request` with a useful JSON error for invalid input.

2. **Redirect**
   - `GET /:code` redirects to the saved URL with a `302` response.
   - Return `404 Not Found` with a JSON error when the code does not exist.

3. **Storage and quality**
   - Store links in memory; no database or external API is needed.
   - Keep the existing `GET /health` endpoint working.
   - Add tests for creating links, invalid input, successful redirects, unknown
     codes, and code uniqueness/collision handling.

The starter includes a JSON 404 fallback and a smoke test. Candidates may
restructure the code, add dependencies, and use any testing approach they
prefer.

### Optional stretch goals

- Reuse a code when the same original URL is submitted again.
- Add an optional expiration time for a short link.
- Track the number of redirects.
- Persist links to a local file so they survive a server restart.
