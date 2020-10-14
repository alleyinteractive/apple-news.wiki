## Coding standards

All [PHP](https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/), [JavaScript](https://make.wordpress.org/core/handbook/best-practices/coding-standards/javascript/), [CSS](https://make.wordpress.org/core/handbook/best-practices/coding-standards/css/) and [HTML](https://make.wordpress.org/core/handbook/best-practices/coding-standards/html/) code must follow [WordPress Coding Standards](https://make.wordpress.org/core/handbook/best-practices/coding-standards/).

## Requirements

It's out of scope for us to tell you exactly how to set up your local development environment, but here are some minimum requirements:

* PHP 5.6 or greater
* A web server like Apache or nginx
* MySQL 5.0 or greater
* WordPress 4.0 or greater

Our ideal recommendations for maximum performance are:

* PHP 7.3
* nginx
* MySQL 5.7 or greater
* The latest version of WordPress 

We use Vagrant on this project. Consider [VVV](https://github.com/Varying-Vagrant-Vagrants/VVV), an open source option that is used by many in the WordPress community.

## Unit tests

All pull requests must have accompanying unit tests if they do not already exist. Any new features will not be considered for merging unless they have unit tests. All tests should be added in the `tests` directory, which follows the same directory structure as the main plugin.

You'll need [PHPUnit](https://phpunit.de/) version 6.5 to run tests for PHP 7 (version 5.7 to test PHP 5.6) and [Composer](https://getcomposer.org/) to complete the installation. Initially, you'll need to set up the test environment, you can do so by running this command from the main plugin directory:

`bin/install-wp-tests.sh <db-name> <db-user> <db-pass> [db-host] [wp-version]`

To install dependencies that are required by the unit tests, simply run this command from the main plugin directory:

`composer install`

After completing the above steps, to run tests, execute the command `phpunit` from the main plugin directory.

## Release schedule

We try to release new versions of the plugin regularly. Any [issues](https://github.com/alleyinteractive/apple-news/issues) scheduled for resolution in a specific plugin version are noted using [milestones](https://github.com/alleyinteractive/apple-news/milestones). If you make a contribution, it will go live with the next version of the plugin once approved.
