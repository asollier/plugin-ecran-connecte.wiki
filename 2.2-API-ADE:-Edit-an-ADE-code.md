This endpoint edits an ADE code.
If a parameter is not passed, it won't be updated.

## Request
- API Version: 1
- Endpoint: ``/wp-json/amu-ecran-connectee/v1/ade/:id``
- Method: ``POST``
- Parameters:
   - ``:id``: \<number\>, ID of the ADE code to edit
   - ``title``: \<string\>, Title of the ADE code to edit
   - ``code``: \<number\>, ADE code to edit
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
The response is empty on success, or an error message and an HTTP response code != 200 if an error occurred.