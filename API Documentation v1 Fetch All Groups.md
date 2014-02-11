`GET /v1/groups`

```
http://test-bandiera.nature.com/api/v1/groups
```

This endpoint returns a list of all groups within Bandiera.

Example Request:

```
curl 'http://test-bandiera.nature.com/api/v1/groups'
```

Example Response:

``` json
{
    "groups": [
        {
            "name": "pubserv"
        },
        {
            "name": "shunter"
        }
    ]
}
```