This endpoint fetches a single information.

## Request
- API Version: 1
- Endpoint: ``/wp-json/amu-ecran-connectee/v1/information/:id``
- Method: ``GET``
- Parameters:
   - ``:id``: \<number\>, ID of the information to fetch

### Example
```https://sautax.alwaysdata.net/wp-json/amu-ecran-connectee/v1/information/1``` - Fetches information with ID 1

## Response
The response is the information data as JSON, or an error message and an HTTP response code != 200 if an error occurred.

### Example
```JSON
{
  "id": "2",
  "title": "Info test",
  "author": {},
  "creationDate": "2021-02-11",
  "expirationDate": "2021-02-27",
  "content": "Ceci est un test",
  "type": "text",
  "adminId": null
}
```