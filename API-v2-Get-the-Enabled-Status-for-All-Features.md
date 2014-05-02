`GET /v2/all`

```
http://bandiera.example.com/api/v2/all
http://bandiera.example.com/api/v2/all?user_group={a_user_group}
```

This endpoint returns the enabled/disabled status (based on the passed URL parameters) for all feature flags within Bandiera.

Example Request:

The following curl requests would show the enabled/disabled status for all the feature flags (with the second example passing through a `user_group` value of `admin` to be considered when setting the status of a feature flag):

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