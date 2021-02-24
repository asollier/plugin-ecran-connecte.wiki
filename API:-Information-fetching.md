This endpoint fetches the document with the ID specified in the route.

## Request
- API Version: 1
- Endpoint: ``/wp-json/amu-ecran-connectee/v1/information``
- Method: ``GET``
- Parameters:
   - ``?limit=``: \<number, facultative\>, Maximum number of information to fetch (Defaults to 25)
   - ``?offset=``: \<number, facultative\>, Offset of the information to fetch (Defaults to 0)

### Example
```https://<my-website>/wp-json/amu-ecran-connectee/v1/information``` - Fetches information n°1 to n°25 (max).  
```https://<my-website>/wp-json/amu-ecran-connectee/v1/information?limit=10&offset=5``` - Fetches information n°6 to n°16 (max)

## Response
The response is the information array formatted in JSON, or nothing and an HTTP response code != 200 if an error occurred.

### Example
```JSON
[
   {
      "id":"1",
      "title":"Info test",
      "author":{},
      "creationDate":"2021-02-11",
      "expirationDate":"2021-02-27",
      "content":"Ceci est un test",
      "type":"text",
      "adminId":null
   },
   {
      "id":"2",
      "title":"Info test 2",
      "author":{},
      "creationDate":"2021-02-18",
      "expirationDate":"2021-02-19",
      "content":"Ceci est un deuxieme test",
      "type":"text",
      "adminId":null
   }
]
```