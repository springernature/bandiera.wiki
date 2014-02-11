`GET /v1/groups/{group_name}/features`

```
http://test-bandiera.nature.com/api/v1/groups/{group_name}/features
```

This endpoint returns a list of all features for a given group within Bandiera.

Example Request:

The following curl request would list all the features for the group "pubserv":

```
curl 'http://test-bandiera.nature.com/api/v1/groups/pubserv/features'
```

Example Response:

``` json
{
    "features": [
        {
            "description": "Show article level metrics?",
            "enabled": true,
            "group": "pubserv",
            "name": "show-article-metrics"
        },
        {
            "description": "Show the new search feature?",
            "enabled": false,
            "group": "pubserv",
            "name": "show-new-search"
        }
    ]
}
```