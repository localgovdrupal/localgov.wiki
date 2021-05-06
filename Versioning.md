Following [the new Drupal version release policy](https://www.drupal.org/node/1015226#release-tags) LocalGov Drupal uses [Semantic Versioning](https://semver.org/).

{major}.{minor}.{patch}
* {major} => Full release with potentially breaking changes
* {minor} => New features with non-breaking changes
* {patch} => Bug fix

Practically: All releases are made by: 

1. making a documented Merge Request from the master branch into the release branch
2. receiving approval from at least one other contributor 
3. merging the changes to the release branch
4. tagging the release branch with the new release tag. 

Minor releases may, major releases will, involve the discussion with the product group.

Each module maintains their versions, including major.minor, independently of each other and the profile as appropriate depending on changes made to them.

When code is accepted into the profile, and so used in production, even when still in 'beta' or development, straight Semantic Versioning will be used without pre-release identifiers, so production sites can manage their updates using composer correctly.

See also https://github.com/localgovdrupal/localgov/wiki/Testing-branches-and-PRs
