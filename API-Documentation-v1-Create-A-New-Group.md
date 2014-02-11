`POST /v1/groups`

```
http://test-bandiera.nature.com/api/v1/groups
```

POSTing a request to this endpoint allows you to create a new feature group within Bandiera, it will then return you an object representing your newly created group.

Example Request:

The following curl request will create a new group in Bandiera called "new-group".

```
curl -X POST -d 'group[name]=new-group' 'http://test-bandiera.nature.com/api/v1/groups'
```

Example Response:

``` json
{
    "group": {
        "name": "new-group"
    }
}
```