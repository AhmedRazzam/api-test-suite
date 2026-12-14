# DummyJSON — API test suite

Automated tests for the public [DummyJSON](https://dummyjson.com) API, written as a Postman
collection and run from the command line with Newman.

API testing is most of what fintech QA actually involves: services, auth, data integrity and
contract behaviour, with no screen to look at.

## What it covers

**Authentication**
- Valid credentials return an access token, saved for later requests
- The token is accepted on a protected endpoint
- The protected endpoint rejects a request with no token
- A wrong password is rejected, without revealing whether the username exists
- Response time stays under the SLA of 2000 ms

**Products — read**
- The list endpoint respects `?limit` and every record carries the required fields with sane types
- A single product returns the requested id
- An unknown id returns 404 with an informative body

**Products — write**
- Creating a product returns 201, a new id, and echoes the submitted payload
- Updating returns 200 and preserves untouched fields
- Deleting reports `isDeleted` with a deletion timestamp

## Structure

```
postman/
  DummyJSON.postman_collection.json   the suite, grouped by auth / read / write
  DummyJSON.postman_environment.json  base URL and the token variable
```

Tests live inside the requests as `pm.test` assertions, so the same collection runs from the
Postman app during development and from Newman in CI.

## Running it

```bash
npm install
npm test
```

HTML report instead:

```bash
npm run test:html
open reports/report.html
```

## One ordering detail worth knowing

The unauthenticated check runs *before* the login request on purpose. DummyJSON sets an
`accessToken` cookie on login as well as returning a bearer token, so a "no token" request placed
after the login would still be authenticated by the cookie jar. Finding that is a good example of
why a negative test needs its own clean state rather than trusting the request order.

## Notes on the target

DummyJSON is a public mock API. Its write endpoints simulate changes and do not persist them, so
the suite asserts on the documented response contract rather than on state surviving between runs.
That limitation is deliberate: it keeps the suite repeatable without setup or cleanup.
