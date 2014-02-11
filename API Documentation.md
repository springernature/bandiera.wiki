Bandiera has a **very** simple JSON API for interacting with the service. Here you shall find a quick overview of how the service works and it's endpoints.

## API Versioning

The current API version is v1. This is the version you should use in production.

All calls need to be versioned to avoid future API releases breaking client code. You can specify which version of the API to use by changing the base URL for your calls e.g. to use v1 it should be:

```
http://bandiera.example.com/api/v1/
```

and your actual calls should look like:

```
http://bandiera.example.com/api/v1/groups
http://bandiera.example.com/api/v1/groups/pubserv/features
```

## Response Codes

When debugging queries that aren't returning what you expect it can be useful to check the HTTP status code being returned by the API.

* 200 - Success. The body of the response should contain the data you requested.
* 404 - Not found. Bandiera doesn't have any information for the feature/group you requested - or the endpoint does not exist.

## API Endpoints

* `GET /v1/all` - [[fetch all data.|API-Documentation-v1-Fetch-All-Data]]
* `GET /v1/groups` - fetch all groups.
* `POST /v1/groups` - create a new group.
* `GET /v1/groups/{group_name}/features` - fetch all features for a group.
* `POST /v1/groups/{group_name}/features` - create a new feature within a group.
* `GET /v1/groups/{group_name}/features/{feature_name}` - fetch information about a specific feature.
* `PUT /v1/groups/{group_name}/features/{feature_name}` - update a specific feature.
