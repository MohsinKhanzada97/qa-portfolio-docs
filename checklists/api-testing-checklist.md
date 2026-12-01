# API Testing Checklist (REST)

**Request and response**
- [ ] Correct status codes: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 415 Unsupported Media Type, 429 Too Many Requests, 500 Server Error (should not appear for bad input)
- [ ] Response body has the documented fields, correct data types and no unexpected nulls
- [ ] Response headers are correct (Content-Type, caching, CORS if relevant)
- [ ] Response time is acceptable for normal requests

**Positive and negative**
- [ ] Valid requests for every method (GET, POST, PUT, PATCH, DELETE)
- [ ] Missing required fields, wrong types, empty values, too-long values
- [ ] Invalid ids, non-existent records, duplicate unique values
- [ ] Wrong HTTP method and wrong content type

**Authentication and authorization**
- [ ] No token, expired token, invalid token return 401
- [ ] A token without permission returns 403
- [ ] A user cannot read or change another user's data by changing an id

**Data and state**
- [ ] Created data is returned by a following GET (create, read, update, delete cycle)
- [ ] Updates change only the intended fields (PATCH)
- [ ] Deleting an item removes it and its related data as designed
- [ ] The database value matches the API response (basic SQL check)

**Pagination, filtering, sorting**
- [ ] Page size, first page, last page, a page beyond the last
- [ ] Filters and sort order return correct results

**Security basics**
- [ ] Special characters and script text are not executed or reflected unsafely
- [ ] Error messages do not reveal stack traces or internal details
- [ ] Sensitive data (passwords, tokens) is never returned or logged

**Tooling tips**
- Postman: collections, environments for each stage, tests on status code, response time and body fields, collection runner for regression.
