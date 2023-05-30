Policy for updates to modules and the profile

See also [Versioning and Releases](/localgovdrupal/localgov/wiki/Versioning-and-releases)

## Configuration

If a module gets new configuration that would be deployed on a new install, either as a fix or feature, this should be pushed to existing sites if it will not cause breaking changes.

If it can be pushed to fix or enhance existing sites it should be added as a hook_install or hook_post_install the relevant modules' install or post_install file. This hook must first check if that affected configuration has already been changed on the site. _If it has been changed_ the hook should not alter the configuration but return information about the alteration that has not been deployed. _If the configuration has not been changed_, the config update can be applied.