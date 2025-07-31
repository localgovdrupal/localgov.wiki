We will be moving all projects to drupal.org 

Things we want to document: 

Background
1. Intro. Why and what?
2. Which modules moved?
3. 'Name spaces, version numbers on github.com / drupal.org and the replace flag'
+ any other FAQs

How to move instructions
1. 4. Dev workflow - test and what to check (x, y and z)

? Special treatment for: Github diffs patches

1. 5. How to update your composer.json (cover core, contrib and dependencies).

? Run a prepared script that 'find / replace' below

For LocalGov core distribution:

Update in root composer.json to require localgov from drupal.org

localgovdrupal/localgov
localgovdrupal/localgov_search_solr

For contrib modules listed in composer.json

e.g.

localgovdrupal/localgov
localgovdrupal/localgov_search_solr

? composer remove localgovdrupal/localgov_module
composer require drupal/localgov_module 

Will composer.lock complain if composer.json is edited instead of using commands?

Update references in patches

e.g. "localgovdrupal/localgov_directories" becomes "drupal/localgov_directories"

1. 6. Where issue queues will be

Help

1. 6. Where to get help


