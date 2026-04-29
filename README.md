# php-docker-demo

A dummy PHP project for the sharing of containerisation on 30 April 2026.

## Building custom PHP + composer images

These images will be used to test `composer install` and `php public/index.php` with different versions of PHP.

```sh
# Building a custom image of PHP 8.5 + composer
podman build -f dockerfile-php-8.5 -t custom-php-8.5:latest

# Building a custom image of PHP 7.4 + composer
podman build -f dockerfile-php-7.4 -t custom-php-7.4:latest
```

## Testing with PHP 8.5

```sh
# Remove previously vendor/ directory, if any
rm -rf vendor/

# Test installing dependencies (which performs platform checks)
MSYS_NO_PATHCONV=1 podman run --rm -v "$PWD":/usr/src/app -w /usr/src/app custom-php-8.5:latest composer install

# Test requiring autoload.php
MSYS_NO_PATHCONV=1 podman run --rm -v "$PWD":/usr/src/app -w /usr/src/app custom-php-8.5:latest php public/index.php
```

## Testing with PHP 7.4

```sh
# Remove previously vendor/ directory, if any
rm -rf vendor/

# Test installing dependencies (which performs platform checks), this part will
# fail because phpoffice/phpspreadsheet requires PHP >= 8
MSYS_NO_PATHCONV=1 podman run --rm -v "$PWD":/usr/src/app -w /usr/src/app custom-php-7.4:latest composer install

# Test requiring autoload.php, this part will fail too because the installation
# of dependencies fails
MSYS_NO_PATHCONV=1 podman run --rm -v "$PWD":/usr/src/app -w /usr/src/app custom-php-7.4:latest php public/index.php
```
