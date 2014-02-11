`PUT /v1/groups/{group_name}/features/{feature_name}`

```
http://test-bandiera.nature.com/api/v1/groups/{group_name}/features/{feature_name}
```

PUTing a request to this endpoint allows you to update a feature. Upon success, it will return a representation of the feature you have just updated.

Example Request:

The following curl request would update the feature "show-article-metrics" (in the group "pubserv"):

```
curl -d 'feature[group]=pubserv&feature[name]=show-article-metrics&feature[description]=Updated+feature+desc&feature[enabled]=false' \
  -X PUT http://test-bandiera.nature.com/api/v1/groups/pubserv/features/show-article-metrics
```

Example Response:

``` json
{
    "feature": {
        "description": "Show new feature?",
        "enabled": false,
        "group": "pubserv",
        "name": "show-new-feature"
    }
}
```
