PHP is supported through a combination of [phpunit](https://phpunit.de/) and [php-coveralls](https://github.com/php-coveralls/php-coveralls).

The following commands will upload the coverage results to opencov.

``` 
phpunit --coverage-clover=build/logs/clover.xml
COVERALLS_REPO_TOKEN=<repo-token> php-coveralls --entry_point=http://127.0.0.1:4000
```