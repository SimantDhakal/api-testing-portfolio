# API Test Cases

Portfolio project by Simant Dhakal (December 2026). Manual API test cases for example REST endpoints in a POS / eCommerce-style backend. Example endpoints only — no production systems or real data.

| ID | Endpoint | Method | Scenario | Expected status | Expected result |
|---|---|---|---|---|---|
| API-01 | /login | POST | Login with valid email and password | 200 | Response contains an auth token and basic user details; no password is returned |
| API-02 | /login | POST | Login with incorrect password | 401 | Error message says credentials are invalid; no token is returned |
| API-03 | /orders | GET | List orders with a valid auth token | 200 | JSON list of orders is returned with id, status, total and created date fields |
| API-04 | /orders | GET | List orders with no auth token | 401 | Error message says authentication is required; no order data is returned |
| API-05 | /orders | GET | List orders with an expired token / session | 401 | Error message indicates the session expired; client is expected to ask the user to sign in again |
| API-06 | /orders | POST | Create an order with valid items and payment details | 201 | New order is created with a unique id and status Pending or Paid as designed |
| API-07 | /orders | POST | Create an order with a missing required field, for example no items | 400 | Validation error names the missing field; no order is created |
| API-08 | /orders | POST | Create an order with invalid values, for example negative quantity | 400 | Validation error explains the invalid value; no order is created |
| API-09 | /orders/{id} | GET | Get an existing order by id | 200 | Response returns that single order with correct items and total |
| API-10 | /orders/{id} | GET | Get an order id that does not exist | 404 | Error message says the order was not found |
| API-11 | /orders/{id} | PUT | Update an order status, for example Pending to Completed | 200 | Response shows the updated status and the change is visible on a follow-up GET |
| API-12 | /orders/{id} | DELETE | Delete / cancel an existing order as an authorized user | 200 | Order is deleted or marked cancelled as designed; a follow-up GET returns 404 or the cancelled status |
| API-13 | /products?search= | GET | Search products with a matching keyword | 200 | Only products matching the search term are returned |
| API-14 | /orders?page=1&limit=10 | GET | Pagination: request the first page with a page size of 10 | 200 | At most 10 orders are returned, with pagination details such as total count or next page |
| API-15 | /orders | POST | Malformed JSON body or server-side failure handling | 400 / 500 | Malformed JSON returns 400 with a clear error; an unexpected server failure returns 500 with a generic error message and no stack trace or sensitive data |

## Checks applied to every response
- Status code matches the scenario (200, 201, 400, 401, 404, 500).
- Error responses have a clear, user-safe message and do not leak passwords, tokens, or stack traces.
- Response fields have the expected names and types, and totals match the items sent.
- Boundary cases: empty list, page beyond the last page, quantity 0, and very long search text.
