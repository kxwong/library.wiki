# Description
Endpoint to create a record which indicate borrower borrow the book

# URL
**HTTP Method: GET**
```url
<YOUR_DOMAIN_NAME>:<PORT_NUMBER>/api/borrowers/<borrowerId>/books/borrow/{bookId}
```
## Example
<table>
<thead><tr><th>Server</th><th>URL</th></tr></thead>
<tbody><tr><td>localhost</td><td>localhost:8080/api/borrowers/1/books/borrow/2</td></tr></tbody>
</table>

# Payload
Not Required

# Respoonse

## Example
```json
{
    "id": 2,
    "book": {
        "id": 20,
        "isbn": "123",
        "title": "Once upon a time 2",
        "author": "Marlin"
    },
    "borrower": {
        "id": 1,
        "name": "wilson",
        "emailAddress": "wilson@test.com"
    },
    "borrowedDate": "2024-09-05T20:29:07.260+00:00",
    "returnedDate": null
}
```

# Possible Error
<table>
<thead><tr><th>Case</th><th>Returned Code</th><th>Error Message</th></tr></thead>
<tbody>
<tr><td>When giving not long value as borrower or book id</td><td>400 Bad Request</td><td>Failed to convert value of type 'java.lang.String' to required type 'java.lang.Long'; For input string: {GIVEN_INVALID_VALUE}</td></tr>
<tr><td>When given borrower id is not existing in system</td><td>404 Not Found</td><td>Borrower not found</td></tr>
<tr><td>When given book id is not existing in system</td><td>404 Not Found</td><td>Book not found</td></tr>
<tr><td>When book with given id has borrow record existed</td><td>422 Unprocessable Entity</td><td>Book is already borrowed</td></tr>
</tbody>
</table>

# Result
New record will be saved in the system
