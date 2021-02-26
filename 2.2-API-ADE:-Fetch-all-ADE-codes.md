This endpoint fetches all currently stored ADE codes.

## Request
- API Version: 1
- Endpoint: ``/wp-json/amu-ecran-connectee/v1/ade``
- Method: ``GET``

## Response
The response is the ADE code array formatted in JSON, or en error message and an HTTP response code != 200 if an error occurred.

### Example
```JSON
[
  {
    "id": "4",
    "type": "halfGroup",
    "title": "2ème an G1A",
    "code": "8400"
  },
  {
    "id": "3",
    "type": "group",
    "title": "2ème an G1",
    "code": "8396"
  },
  {
    "id": "2",
    "type": "year",
    "title": "2ème an",
    "code": "8395"
  }
]
```