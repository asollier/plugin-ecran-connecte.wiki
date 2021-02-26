This endpoint edits a textual information.
If a parameter is not passed, it won't be updated.

## Request
- API Version: 1
- Endpoint: ``/wp-json/amu-ecran-connectee/v1/information/:id``
- Method: ``POST``
- Parameters:
   - ``:id``: \<number\>, ID of the information to edit
   - ``title``: \<string, facultative\>, Title of the information to edit
   - ``content``: \<string, facultative\>, Content of the information to edit
   - ``expiration-date``: \<string, facultative\>, New expiration date for this information

### Example
```JSON
{
  "title": "Test",
  "content": "Ceci est un test.",
  "expiration-date": "2021-02-28T13:37:58+00:00"
}
```

## Response
The response is empty on success, or an error message and an HTTP response code != 200 if an error occurred.