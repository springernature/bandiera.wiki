**PLEASE NOTE:** This API interface is now deprecated and will be removed at some point in the future.

***

`POST /v1/groups/{group_name}/features`

```
http://bandiera.example.com/api/v1/groups/{group_name}/features
```

POSTing a request to this endpoint allows you to create a new feature within a group. Upon success, it will return a representation of the feature you have just created.

Example Request:

The following curl request would add a new feature to the group "pubserv":

```
curl -X POST -d 'feature[name]=show-new-feature&feature[description]=Show+new+feature%3F&feature[enabled]=false' \
  http://bandiera.example.com/api/v1/groups/pubserv/features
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