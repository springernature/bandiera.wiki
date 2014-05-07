We're not going to go into details about what feature flags (or feature toggles, flips or other such names as they are commonly called) are here, rather *how* they work in Bandiera.  For more information on feature flagging and how useful the practice can be, see these notes:

* http://en.wikipedia.org/wiki/Feature_toggle
* http://martinfowler.com/bliki/FeatureToggle.html
* http://blog.disqus.com/post/789540337/partial-deployment-with-feature-switches
* http://codeascraft.com/2011/02/04/how-does-etsy-manage-development-and-operations/

# Features in Bandiera

In Bandiera (since version 2.0.0) there are two classes of feature flags - 'basic' and 'user group'...

## Basic Feature Flags

Basic feature flags are binary operators that have no special configuration logic (i.e. the 'User Groups' fields in the edit form are blank).  In these features their `active` state translates directly into their `enabled` state when your clients come to ask if a feature should be enabled or disabled, (i.e. if `active` is 'on', `enabled` will be 'true'; and if `active` is 'off', `enabled` will be 'false').

## User Group Feature Flags

A 'user group' feature flag is one where one or both of the fields in the 'User Groups' section of the edit form has some values entered in them (these flags will also have a tick in the 'User Groups?' column on the Bandiera home page).  In these features, the `active` state acts as follows:

* `active` is 'on' - consider the user group settings before responding with an `enabled` state (on a per-request basis).
* `active` is 'off' - the `enabled` state will **always** be 'false'.

If the `active` state is 'on', all API or client requests for the `enabled` state should also supply a `user_group` parameter when asking if a feature flag is enabled or not - **if this parameter is not passed through**, it is *most* likely the `enabled` state will **always** be false<sup>†</sup>.  Please consult the documentation for your client library as to how to pass this value through, or the [[API Documentation]] if you are using the API directly.

### Exact Match List

The User Groups 'Exact Match List' is a pretty simple thing - in the feature flag edit form there is a text box for you to enter the names of your user groups that you would like to enable this given feature flag for (one user group per-line).  If your client or API request passes in one of these user groups (as the `user_group` parameter), the `enabled` value will be 'true'.

**NOTE:** You are allowed to enter blank lines into the Exact Match List in order to make a long list easier to scan read - these will be ignored when matching the `user_group` parameter against your list.

### Regular Expression

The User Groups 'Regular Expression' allows you to specify a regular expression to match against the incoming `user_group` parameter. If the regular expression matches the `user_group`, then the `enabled` value will be true.

i.e. If you have a regular expression of '.+_admin', then anything that ends in '_admin' will match - e.g. 'super_admin', 'user_admin', 'content_admin' etc. etc.

### Mixing Exact Matches and Regular Expressions

...

### How to Use User Groups

...

## Glossary

* `active` - A feature flags `active` state defines whether a flag is 'active' or not and has the potential to be `enabled` - i.e. if a flag is **not** active, it's `enabled` state will **always** be 'false' or 'off'.  Think of it as a kill-switch for your feature flags.
* `enabled` - A feature flags `enabled` state dictates what your applications should be using to decide whether to show a feature to a user or not.  This is a simple boolean value (true/false) that will be returned via the API endpoints.

---

<sup>†</sup> This is not strictly correct as it is possible for you to configure a regular expression user group that matches an empty string or no value - but if you do that, it's your choice...

