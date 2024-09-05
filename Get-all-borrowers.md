# Description
Endpoint to retrieve all the available books

# URL
**HTTP Method: GET**
```url
<YOUR_DOMAIN_NAME>:<PORT_NUMBER>/api/borrowers
```
## Example
<table>
<thead><tr><th>Server</th><th>URL</th></tr></thead>
<tbody><tr><td>localhost</td><td>localhost:8080/api/borrowers</td></tr></tbody>
</table>

# Payload
Not Required

# Respoonse

## Example
```json
[
    {
        "id": 1,
        "name": "Jason",
        "emailAddress": "jason@test.com"
    },
    {
        "id": 2,
        "name": "Eason",
        "emailAddress": "eason@test.com"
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
