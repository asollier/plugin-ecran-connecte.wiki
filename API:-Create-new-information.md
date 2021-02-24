This endpoint adds a new textual information to the TV.

## Request
- API Version: 1
- Endpoint: ``/wp-json/amu-ecran-connectee/v1/information``
- Method: ``POST``
- Parameters:
   - ``title``: \<string\>, Title of the information to add
   - ``content``: \<string\>, Content of the information to add
   - ``expiration-date``: \<string\>, Expiration date for this information

### Example
```JSON
{
  "title": "Test",
  "content": "Ceci est un test.",
  "expiration-date": "2021-02-28T13:37:58+00:00"
}
```

## Response
The response is the ID of the created information as JSON, or an error message and an HTTP response code != 200 if an error occurred.

### Success response example
```JSON
{
  "id": 1
}
```