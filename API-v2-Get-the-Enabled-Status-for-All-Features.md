`GET /v2/all`

```
http://bandiera.example.com/api/v2/all
http://bandiera.example.com/api/v2/all?user_group=admin
```

This endpoint returns **the enabled status** (based on the passed URL parameters) for all feature flags within Bandiera.

Example Request:

```
curl 'http://bandiera.example.com/api/v2/all'
curl 'http://bandiera.example.com/api/v2/all?user_group=admin'
```

Example Response:

``` json
{
  "response": {
    "pubserv": {
      "show-article-metrics": true,
      "show-new-search": false
    },
    "shunter": {
      "themes": false
    }
  }
}
```