## Creating entities to use in tests

Suggestion from localgovdrupal/localgov_core#8

If the test is checking what happens with an entity to make the entity use [`*CreationTrait`](https://api.drupal.org/api/drupal/9.0.x/search/CreationTrait)s like [`NodeCreationTrait`](https://api.drupal.org/api/drupal/core!modules!node!tests!src!Traits!NodeCreationTrait.php/trait/NodeCreationTrait), [`ContentTypeCreationTrait`](https://api.drupal.org/api/drupal/core%21modules%21node%21tests%21src%21Traits%21ContentTypeCreationTrait.php/trait/ContentTypeCreationTrait), [`BlockCreationTrait`](https://api.drupal.org/api/drupal/core%21modules%21block%21tests%21src%21Traits%21BlockCreationTrait.php/trait/BlockCreationTrait)... in preference to posting the form in the UI.

## Testing creating entities

Another suggestion for review. If the test is to actually check the creation of an entity, fill in the form explicitly field by field 'as a user' using the Mink Session:

[`Drupal\Tests\BrowserTestBase`](https://api.drupal.org/api/drupal/core!tests!Drupal!Tests!BrowserTestBase.php/function/BrowserTestBase%3A%3AgetSession/)`::`[`getSession()`](https://api.drupal.org/api/drupal/core!tests!Drupal!Tests!BrowserTestBase.php/function/BrowserTestBase%3A%3AgetSession/)::[`getPage()`](http://mink.behat.org/en/latest/guides/session.html?highlight=getPage#interacting-with-the-page) and then any of the methods like `fillField`, `selectFieldOptions`, `checkField`, `pressButton`... [more details in the docs](http://mink.behat.org/en/latest/guides/interacting-with-pages.html).

This rather than automating all the fields together with [`drupalPostForm`](https://api.drupal.org/api/drupal/core%21tests%21Drupal%21Tests%21UiHelperTrait.php/function/UiHelperTrait%3A%3AdrupalPostForm).

Example [PagesIntegrationTest](https://github.com/localgovdrupal/localgov_services/blob/master/tests/src/Functional/PagesIntegrationTest.php#L69) probably not the best example, but to hand, please for a better commented exclusively form example.