This endpoint adds a new ADE code.

## Request
- API Version: 1
- Endpoint: ``/wp-json/amu-ecran-connectee/v1/ade``
- Method: ``POST``
- Parameters:
   - ``title``: \<string\>, Title of the ADE code to add
   - ``code``: \<number\>, ADE code to add
   - ``type``: \<string\>, Type of code (Must be ``year``, ``group`` or ``halfGroup``)

### Example
```JSON
{
  "title": "Test",
  "code": 10000,
  "type": "year"
}
```

## Response
The response is the ID of the created ADE code as JSON, or an error message and an HTTP response code != 200 if an error occurred.

### Success response example
```JSON
{
  "id": 1
}
```