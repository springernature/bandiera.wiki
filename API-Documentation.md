Bandiera has a **very** simple JSON/JSONP API for interacting with the service. Here you shall find a quick overview of how the service works and it's endpoints.

## API Versioning

The current API version is v2. This is the version you should use in production.

All calls need to be versioned to avoid future API releases breaking client code. You can specify which version of the API to use by changing the base URL for your calls e.g. to use v2 it should be:

```
http://bandiera.example.com/api/v2/
```

and your actual calls should look like:

```
http://bandiera.example.com/api/v2/all
http://bandiera.example.com/api/v2/groups/pubserv/features
http://bandiera.example.com/api/v2/groups/pubserv/features/show-article-metrics
```

## Response Codes

By design, bandiera will **always** respond with a 200 (OK) HTTP status code. This is obvious for the `/all` endpoint, this is a valid and static endpoint, but it is particularly important on the last two (more dynamic) endpoint examples listed above.  Even if you request a group/feature that doesn't exist within the Bandiera database, you will still receive a 200 response.  More details on this functionallity and what it means can be found on the API endpoint detail pages below.

Obviously, if there is a server error, you **will** get a 500 HTTP status - your client library should/will handle this eventuality for you.

## API Endpoints

* `GET /v2/all` - [[get the enabled status for all features|API-v2-Get-the-Enabled-Status-for-All-Features]]
* `GET /v2/groups/{group_name}/features` - [[get the enabled status for all features within a group|API-v2-Get-the-Enabled-Status-for-All-Features-Within-a-Group]]
* `GET /v2/groups/{group_name}/features/{feature_name}` - [[get the enabled status for a feature|API-v2-Get-the-Enabled-Status-for-a-Feature]]

## Deprecated API Endpoints

These API endpoints are still available from the service, but they will be removed soon.  If you, or your client libraries are using these endpoints we suggest you update to use the latest API version as soon as possible.

* `GET /v1/all` - [[fetch all data|API-Documentation-v1-Fetch-All-Data]].
* `GET /v1/groups` - [[fetch all groups|API-Documentation-v1-Fetch-All-Groups]].
* `POST /v1/groups` - [[create a new group|API-Documentation-v1-Create-A-New-Group]].
* `GET /v1/groups/{group_name}/features` - [[fetch all features for a group|API-Documentation-v1-Fetch-All-Features-For-A-Group]].
* `POST /v1/groups/{group_name}/features` - [[create a new feature within a group|API-Documentation-v1-Create-A-New-Feature-Within-A-Group]].
* `GET /v1/groups/{group_name}/features/{feature_name}` - [[fetch information about a specific feature|API-Documentation-v1-Fetch-Information-About-A-Specific-Feature]].
* `PUT /v1/groups/{group_name}/features/{feature_name}` - [[update a specific feature|API-Documentation-v1-Update-A-Specific-Feature]].
