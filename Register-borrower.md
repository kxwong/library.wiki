# Description
Endpoint to register borrower

# URL
**HTTP Method: POST**
```url
<YOUR_DOMAIN_NAME>:<PORT_NUMBER>/api/borrowers
```
## Example
<table>
<thead><tr><th>Server</th><th>URL</th></tr></thead>
<tbody><tr><td>localhost</td><td>localhost:8080/api/borrowers</td></tr></tbody>
</table>

# Payload
<table>
<thead><tr><th>Parameter name</th><th>Optional</th><th>Description</th><th>Example</th></tr></thead>
<tbody>
<tr><td>id</td><td>YES</td><td>ID of borrower. Used to update the borrower information when applied</td><td>1</td></tr>
<tr><td>name</td><td>NO</td><td>Name of borrower</td><td>Marlin</td></tr>
<tr><td>emailAddress</td><td>NO</td><td>Email address of borrower</td><td>test@test.com</td></tr>
</tbody>
</table>

# Respoonse

## Example
```json
[
    {
        "id": 1,
        "name": "Wilson",
        "emailAddress": "wilson@test.com"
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
<tbody>
<tr><td>When name is not provided in the payload or null/empty value given</td><td>500 Internal Server Error</td><td>Name must not be null or empty</td></tr>
<tr><td>When email address is not provided in the payload or null/empty value given</td><td>500 Internal Server Error</td><td>Email address must not be null or empty</td></tr>
</tbody>
</table>

# Result
Borrower will be saved/updated in the system
