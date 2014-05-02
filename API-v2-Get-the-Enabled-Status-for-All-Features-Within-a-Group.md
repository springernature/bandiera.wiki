`GET /v2/groups/{group_name}/features`

```
http://example.com/api/v2/groups/{group_name}/features
http://example.com/api/v2/groups/{group_name}/features?user_group={a_user_group}
```

This endpoint returns the enabled/disabled status (based on the passed URL parameters) for all feature flags for a given group within Bandiera.

### Example Request:

The following curl requests would show the enabled/disabled status for all the features in the group "pubserv" (with the second example passing through a `user_group` value of `admin` to be considered when setting the status of a feature flag):

```
curl 'http://example.com/api/v2/groups/pubserv/features'
curl 'http://example.com/api/v2/groups/pubserv/features?user_group=admin'
```

### Example Response:

``` json
{
  "response": {
    "show-article-metrics": true,
    "show-new-search": false
  }
}
```

### When a Group or Feature Does Not Exist...

If you request information for a group that does not exist, Bandiera will return a default response (in this case an empty hash), along with a warning.

```json
{
  "response": { },
  "warning": "This group does not exist in the Bandiera database."
}
```
