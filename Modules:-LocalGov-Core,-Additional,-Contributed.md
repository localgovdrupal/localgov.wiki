LocalGov Drupal is made up with a [modular structure](https://github.com/localgovdrupal/localgov/wiki/Developers:-Modul%5Bar%5De-structure) so you can use what is needed. The [profile](https://github.com/localgovdrupal/localgov) includes [a set of modules](https://github.com/localgovdrupal/localgov/blob/2.x/composer.json#L23) of which only [some are enabled by default](https://github.com/localgovdrupal/localgov/blob/2.x/localgov.info.yml#L40). As it's grown in addition to these modules more have been developed for particular use cases.

## Profile modules

[List of modules are here](https://docs.localgovdrupal.org/devs/general/custom-modules.html).
@todo move that table here? Correct it, or drop the required column?

## Contrib modules

| Module | Repository | Description |
|---|---|---|
| Sitewide Search Solr | [localgovdrupal/localgov_search_solr](https://github.com/localgovdrupal/localgov_search_solr) | A drop-in starter configuration for a solr backend to replace the Database Search API backend for [Sitewide Search](https://github.com/localgovdrupal/localgov_search) |
| ModernGov | [localgovdrupal/localgov_moderngov](https://github.com/localgovdrupal/localgov_moderngov) | Template for integration with ModernGov |
| LocalGov Blogs | [localgovdrupal/localgov_blogs](https://github.com/localgovdrupal/localgov_blogs) | Blog post content type and listing page for LocalGov Drupal. |
| LocalGov Outpost | [localgovdrupal/localgov_outpost](https://github.com/localgovdrupal/localgov_outpost) | Integration with Outpost directory service. |
| LocalGov CQC | [localgovdrupal/localgov_cqc](https://github.com/localgovdrupal/localgov_cqc) | Integration with Care Quality Commission widget. |
| LocalGov Forms | [localgovdrupal/localgov_forms](https://github.com/localgovdrupal/localgov_form) | Provides additional configuration, styling and components for the Drupal Webform module. |
| LocalGov Multilingual | [localgovdrupal/localgov_multilingual](https://github.com/localgovdrupal/localgov_multilingual) | Adds multilingual functionality to LocalGov Drupal |