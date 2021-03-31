This page is process guide to help you setup up WPAdcenter development environment on your local machine. It should work on Linux, macOS, or Windows 10 with the Linux Subsystem.

## Table of Contents

- [Pre-requisites](#pre-requisites)
- [Configure a local WordPress instance](#configure-a-local-wordpress-instance)
- [Clone WPAdCenter repository](#clone-wpadcenter-repository)
- [Install dependencies and generate assets](#install-dependencies-and-generate-assets)
- [Additional resources](#additional-resources)

## Pre-requisites

Before starting, make sure you have the following software installed and working on your machine:

1. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to clone the WPAdCenter repository (or your fork of the WPAdCenter repository).
2. [NVM](https://github.com/nvm-sh/nvm) to install Node.js and NPM.
3. [Composer](https://getcomposer.org/download/) to install PHP packages required by WPAdCenter. It's also necessary to use the PHP CodeSniffer that ensures your code follows code standards.

## Configure a local WordPress instance

For this guide we will use [VVV](https://github.com/Varying-Vagrant-Vagrants/VVV), which is a local WordPress development environment built using Vagrant and VirtualBox, to run a local WordPress instance and install WPAdCenter on top of it. But it is worth noting that it is possible to set up a WPAdCenter development environment using several other stacks (docker, LAMP, etc). If you opt to use a solution other than VVV, you can skip to the next section. Keep in mind that you might need to make some small adjustments to the steps in the rest of this guide.

To configure our local WordPress instance, you will need to:

1. Install [VirtualBox](https://www.virtualbox.org/)
2. Install [vagrant](https://www.vagrantup.com/)
3. Install and provision [VVV](https://varyingvagrantvagrants.org/docs/en-US/installation/)
4. If everything worked as expected, you should have a WordPress installation running on the following URL: https://one.wordpress.test. This is the WP site that we will use to install WooCommerce.

## Clone WPAdCenter repository

To install WPAdCenter on your WordPress installation, you need to decide whether you will clone the WPAdCenter repository directly or your WPAdCenter fork. If you plan to contribute to WPAdCenter code base, it is recommended that you clone your fork. If needed, see [this GitHub document on how to create a fork](https://help.github.com/en/articles/fork-a-repo).

In your terminal:

1. Go to the WordPress plugins directory:
    ```
    $ cd ~/vagrant-local/www/wordpress-one/public_html/wp-content/plugins/
    ```
2. Clone the repository:
    * If cloning WPAdCenter repository:
    ```
    $ git clone git@github.com:wpeka/wpadcenter.git
    ```
    * If cloning your own fork replace `USER_NAME` with your GitHub username:
    ```
    $ git clone git@github.com:USER_NAME/wpadcenter.git
    ```

## Install dependencies and generate assets

To install WPAdCenter dependencies (this includes some functionality such as Gutenberg Blocks and the REST API that are developed as separate projects and Grunt that is used to generated minified versions of the SCSS and JS files):

```
$ cd ~/vagrant-local/www/wordpress-one/public_html/wp-content/plugins/wpadcenter
$ nvm install
$ nvm use
$ npm install
$ composer install
```

The source code found on GitHub does not contain compiled CSS or Javascript. To generate those assets run the following command from the WPAdCenter root directory:

```
npm run build
```

_Note: Depending on your PHP settings, you may encounter an out-of-memory error similar to the following..._

```
> wp i18n make-pot . --exclude=".github,.wordpress-org,bin,sample-data,node_modules,tests" --slug=wpadcenter '--skip-audit'
Plugin file detected.

Fatal error: Allowed memory size of 134217728 bytes exhausted (tried to allocate 67108872 bytes) in /Users/exampleuser/vagrant-local/www/woocommerce-dev/public_html/wp-content/plugins/wpadcenter/vendor/mck89/peast/lib/Peast/Syntax/Utils.php on line 37
```

_If this happens, increase the `memory_limit` setting in your php.ini configuration file and re-run `npm run build`._

To automatically rebuild the assets whenever a JS or SCSS file is modified run:

```
npm run build-watch
```

## Additional resources

1. [Running unit tests](https://github.com/wpeka/wpadcenter/blob/trunk/tests/README.md)
2. [Running e2e tests](https://github.com/wpeka/wpadcenter/wiki/)
3. [Extra VVV configurations](https://github.com/wpeka/wpadcenter/wiki/)