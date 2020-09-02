## Namespace prefix

Modules or projects that are part of the distribution should start with "LocalGov ".

The human readable name should not include the work Drupal in the module name. 

For example:  "LocalGov Workflows". 

Not: "LocalGovDrupal Workflows"

### Content types, views, and modules 

The machine name prefix is always a descriptive name with `localgov_` prefix.
    
### Fields 

* New, and refactored, fields drop `field_` prefix.
* Fields with no shared storage `bundle` `_` `descriptive_name`,
* Fields with shared storage `descriptive_name`

In all cases this should result in the field starting `localgov_` if it's provided by the profile; and encourage `site_` for site specific extensions.

## View Displays

New, and refactored, view displays get descriptive names (rather than page_1 etc.)
