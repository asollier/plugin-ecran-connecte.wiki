This endpoint fetches a single ADE code.

## Request
- API Version: 1
- Endpoint: ``/wp-json/amu-ecran-connectee/v1/ade/:id``
- Method: ``GET``
- Parameters:
   - ``:id``: \<number\>, ID of the ADE code to fetch

### Example
```https://sautax.alwaysdata.net/wp-json/amu-ecran-connectee/v1/ade/2``` - Fetches the ADE code with ID 2

## Response
The response is the ADE code data as JSON, or an error message and an HTTP response code != 200 if an error occurred.

### Example
```JSON
{
  "id": "2",
  "type": "year",
  "title": "2ème an",
  "code": "8395"
}
```