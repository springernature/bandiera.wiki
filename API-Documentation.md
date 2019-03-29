Bandiera has a **very** simple JSON/JSONP API for interacting with the service. Here you shall find a quick overview of how the service works and it's endpoints.

## API Versioning

The current API version is v2. This is the version you should use in production.

All calls need to be versioned to avoid future API releases breaking client code. You can specify which version of the API to use by changing the base URL for your calls e.g. to use v2 it should be:

```
http://example.com/api/v2/
```

and your actual calls should look like:

```
http://example.com/api/v2/all
http://example.com/api/v2/groups/pubserv/features
http://example.com/api/v2/groups/pubserv/features/show-article-metrics
```

## Response Codes

By design, Bandiera will **always** respond with a 200 (OK) HTTP status code<sup>†</sup>. This is obvious for the `/all` endpoint, this is a valid and static endpoint, but it is particularly important on the last two (more dynamic) endpoint examples listed above.  Even if you request a group/feature that doesn't exist within the Bandiera database, you will still receive a 200 response.  More details on this functionality and what it means can be found on the API endpoint detail pages below.

<sup>†</sup> Obviously, if there is a server error, you **will** get a 500 HTTP status - your client library should/will handle this eventuality for you.

## API Endpoints

* `GET /v2/all` - [[get the enabled status for all features|API-v2-Get-the-Enabled-Status-for-All-Features]]
* `GET /v2/groups/{group_name}/features` - [[get the enabled status for all features within a group|API-v2-Get-the-Enabled-Status-for-All-Features-Within-a-Group]]
* `GET /v2/groups/{group_name}/features/{feature_name}` - [[get the enabled status for a feature|API-v2-Get-the-Enabled-Status-for-a-Feature]]
