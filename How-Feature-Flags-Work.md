We're not going to go into details about what feature flags (or feature toggles, flips or other such names as they are commonly called) are here, rather *how* they work in Bandiera.  For more information on feature flagging and how useful the practice can be, see these notes:

* http://en.wikipedia.org/wiki/Feature_toggle
* http://martinfowler.com/bliki/FeatureToggle.html
* http://blog.disqus.com/post/789540337/partial-deployment-with-feature-switches
* http://codeascraft.com/2011/02/04/how-does-etsy-manage-development-and-operations/

# Features in Bandiera

In Bandiera (since version 2.0.0) there are two classes of feature flags:

* **Basic** - binary operator, (no special user group configuration logic), it's `active` state translates directly into it's `enabled` state when your clients come to ask if a feature should be enabled or disabled.
* **User Group** - ...

## Basic Feature Flags

## User Group Feature Flags

## Glossary

* `active` - 
* `enabled` -