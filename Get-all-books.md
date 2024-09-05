# Description
Endpoint to retrieve all the available books

# URL
**HTTP Method: POST**
```url
<YOUR_DOMAIN_NAME>:<PORT_NUMBER>/api/books
```
## Example
<table>
<thead><tr><th>Server</th><th>URL</th></tr></thead>
<tbody><tr><td>localhost</td><td>localhost:8080/api/books</td></tr></tbody>
</table>

# Payload
Not Required

# Respoonse

## Example
```json
[
    {
        "id": 1,
        "isbn": "9781234567897",
        "title": "Once upon a time",
        "author": "Marlin"
    },
    {
        "id": 2,
        "isbn": "9781234567897",
        "title": "Once upon a time",
        "author": "Marlin"
    },
    {
        "id": 3,
        "isbn": "9781234567922",
        "title": "Once upon a time 2",
        "author": "Marlin Jr"
    }
]
```

# Possible Error
<table>
<thead><tr><th>Case</th><th>Returned Code</th><th>Error Message</th></tr></thead>
<tbody><tr><td colspan=3>Not applicable</td></tr></tbody>
</table>

# Result
No data in the system will be affected
