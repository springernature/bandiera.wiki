We're not going to go into details about what feature flags (or feature toggles, flips or other such names as they are commonly called) are here, rather *how* they work in Bandiera.  For more information on feature flagging and how useful the practice can be, see these notes:

* http://en.wikipedia.org/wiki/Feature_toggle
* http://martinfowler.com/bliki/FeatureToggle.html
* http://blog.disqus.com/post/789540337/partial-deployment-with-feature-switches
* http://codeascraft.com/2011/02/04/how-does-etsy-manage-development-and-operations/

# Features in Bandiera

In Bandiera (since version 2.0.0) there are two classes of feature flags - 'basic' and 'user group'...

## Basic Feature Flags

Basic feature flags are binary operators that have no special configuration logic (i.e. the 'User Groups' fields in the edit form are blank).  In these features their `active` state translates directly into their `enabled` state when your clients come to ask if a feature should be enabled or disabled.

## User Group Feature Flags

A 'user group' feature flag is one where one or both of the fields in the 'User Groups' section of the edit form has some values entered in them (these flags will also have a tick in the 'User Groups?' column on the Bandiera home page).  In these features, the `active` state acts as follows:

* `active` is 'on' - consider the user group settings before responding with an `enabled` state (on a per-request basis).
* `active` is 'off' - the `enabled` state will **always** be off/disabled/false.

If the `active` state is 'on', all API or client requests for the `enabled` state should also supply a `user_group` parameter when asking if a feature flag is enabled or not - **if this parameter is not passed through**, the `enabled` state will **always** be off/disabled/false.  Please consult the documentation for your client library as to how to pass this value through, or the [[API Documentation]] if you are using the API directly.

### Exact Match List

...

### Regular Expression

...

## Glossary

* `active` - A feature flags `active` state defines whether a flag is 'active' or not and has the potential to be `enabled` - i.e. if a flag is **not** active, it's `enabled` state will **always** be 'false' or 'off'.  Think of it as a kill-switch for your feature flags.
* `enabled` - A feature flags `enabled` state dictates what your applications should be using to decide whether to show a feature to a user or not.  This is a simple boolean value (true/false) that will be returned via the API endpoints.