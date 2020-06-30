Sometimes we need to test a pull request that requires an installation with composer.

To install the project from scratch, we're running the following command

`composer create-project localgovdrupal/localgov-project MY_PROJECT --stability dev --no-cache`

This will pull down the localgovdrupal/localgov-project, read the composer.json,
 
https://github.com/localgovdrupal/localgov_project/blob/master/composer.json

then start to pull dependencies, such as this project, which then requires localgov_services

https://github.com/localgovdrupal/localgov/blob/master/composer.json#L20

If we have a pull request on a specific branch on a specific repository, we might want to test that a full fresh build and install works as expected. 

To do this we can creat branches on all repos in the dependency chain and test. 

For example: 





