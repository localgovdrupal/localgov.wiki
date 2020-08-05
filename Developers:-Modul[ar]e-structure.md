A design requirement for the project is that each suite of modules can be installed independently of the install profile and each other. Another Council Drupal site can choose to install only the **Step-by-step** module, or the **Directories** with one entry type, just **Campaigns** alone without any of the other modules (except for Core). They can also install a selection of them, or take the whole profile.
To facilitate this there should be no hard dependencies between composer installable modules, but they can optionally extend and integrate with each other. For example: If **Step-by-step** is installed it does not require **Services**, but if it is already installed, or equally later installed, the fields will be automatically added to the Step-by-step content type so it integrates with Services.

## Examples of patterns to do this in the code

### Conditional content

### Reacting on creation of fields