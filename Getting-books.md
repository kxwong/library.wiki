# Description
Endpoint to retrieve all the available books

# URL
**HTTP Method: GET**
```url
<YOUR_DOMAIN_NAME>:<PORT_NUMBER>/api/books
```
## Example
<table>
<thead><tr><th>Server</th><th>URL</th></tr></thead>
<tbody><tr><td>localhost</td><td>localhost:8080/api/books</td></tr></tbody>
</table>

# Payload
<table>
<thead><tr><th>Parameter name</th><th>Optional</th><th>Description</th><th>Example</th></tr></thead>
<tbody>
<tr><td>id</td><td>YES</td><td>ID of book. Used to update the books information when applied</td><td>1</td></tr>
<tr><td>author</td><td>NO</td><td>Author of book</td><td>Marlin</td></tr>
<tr><td>isbn</td><td>NO</td><td>ISBN of book</td><td>9781234567897</td></tr>
<tr><td>title</td><td>NO</td><td>Title of book</td><td>Once upon a time</td></tr>
</tbody>
</table>

# Respoonse

## Example
```json
{
    "id": 1,
    "isbn": "9781234567897",
    "title": "Once upon a time",
    "author": "Marlin"
}
```

# Possible Error
<table>
<thead><tr><th>Case</th><th>Returned Code</th><th>Error Message</th></tr></thead>
<tbody>
<tr><td>When ISBN is not provided in the payload or null/empty value given</td><td>500 Internal Server Error</td><td>ISBN must not be null or empty</td></tr>
<tr><td>When Title is not provided in the payload or null/empty value given</td><td>500 Internal Server Error</td><td>Title must not be null or empty</td></tr>
<tr><td>When Author is not provided in the payload or null/empty value given</td><td>500 Internal Server Error</td><td>Author must not be null or empty</td></tr>
<tr><td>When ISBN of book is duplicate with other existed book yet has different title or author from recorded</td><td>409 Conflict</td><td>Book with ISBN [<ISBN_OF_BOOK>] must have the same title and author </td></tr>
</tbody>
</table>

# Result
Book will be saved/updated in the system
