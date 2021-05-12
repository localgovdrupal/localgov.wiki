Following [the new Drupal version release policy](https://www.drupal.org/node/1015226#release-tags) LocalGov Drupal uses [Semantic Versioning](https://semver.org/).

{major}.{minor}.{patch}
* {major} => Full release with potentially breaking changes
* {minor} => New features with non-breaking changes
* {patch} => Bug fix

## How a release is made

Practically speaking, all releases are made by: 

1. making a documented Merge Request from the main development branch (1.x, 2.x...) into the relevant release branch
2. receiving approval from at least one other contributor from another organisation
3. merging the approved changes to the release branch
4. tagging the release branch with the new release tag

## Communications around a release

Some releases will involve the discussion with the Product Group as well as the Technical Group. Major releases will defintely require discusison between the Product Group and Techincal Group to co-ordinate and notify as many stakeholders as possible. Minor releases may or may not require discussion with the Product Group.

## Project and module versions

Each project or module maintains its own version number, including major and minor, independently of each other and independently of the installation profile as appropriate, depending on changes made to that project.

When code is accepted into the profile, and so used in production, even when still in 'beta' or development, straight Semantic Versioning will be used without pre-release identifiers, so production sites can manage their updates using composer correctly.

See also https://github.com/localgovdrupal/localgov/wiki/Testing-branches-and-PRs
