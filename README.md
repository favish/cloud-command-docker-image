# Cloud-Command Docker image

### Notes
These images are meant to be rather beefy images with tools an operator might use to analyze and debug issues with services.

You exec in to one of these to perform CLI based actions against the pod of the target type.

### Changelog

## [8.5-debian] - 2026-12-17
- Rebuild on `favish/php-fpm:8.5-debian`, which is now PHP 8.5.14.

## [8.4-debian] - 2026-12-17
- Rebuild on `favish/php-fpm:8.4-debian`, which is now PHP 8.4.29.

## [8.3-debian] - 2026-12-17
- Rebuild on `favish/php-fpm:8.3-debian`, which is now PHP 8.3.38.

## [8.2-debian] - 2026-12-17
- Rebuild on `favish/php-fpm:8.2-debian`, which is now PHP 8.2.37.

## [8.5-debian] - 2026-11-19
- Rebuild on `favish/php-fpm:8.5-debian`, which is now PHP 8.5.13.

## [8.4-debian] - 2026-11-19
- Rebuild on `favish/php-fpm:8.4-debian`, which is now PHP 8.4.28.

## [8.3-debian] - 2026-11-19
- Rebuild on `favish/php-fpm:8.3-debian`, which is now PHP 8.3.37.

## [8.2-debian] - 2026-11-19
- Rebuild on `favish/php-fpm:8.2-debian`, which is now PHP 8.2.36.

## [8.5-debian] - 2026-10-21
- Rebuild on `favish/php-fpm:8.5-debian`, which is now PHP 8.5.12.

## [8.4-debian] - 2026-10-21
- Rebuild on `favish/php-fpm:8.4-debian`, which is now PHP 8.4.27.

## [8.3-debian] - 2026-10-21
- Rebuild on `favish/php-fpm:8.3-debian`, which is now PHP 8.3.36.

## [8.2-debian] - 2026-10-21
- Rebuild on `favish/php-fpm:8.2-debian`, which is now PHP 8.2.35.

## [8.5-debian] - 2026-10-01
- Rebuild on `favish/php-fpm:8.5-debian`, which is now PHP 8.5.11.
- Image is now built and published by GitHub Actions instead of CircleCI.

## [8.5-debian] - 2026-05-21
- Add image for PHP-FPM 8.5-debian, based from `favish/php-fpm:8.5-debian`, which is PHP 8.5.6.

## [8.4-debian] - 2026-05-21
- Add image for PHP-FPM 8.4-debian, based from `favish/php-fpm:8.4-debian`.

## [8.3-debian] - 2026-05-21
- Add image for PHP-FPM 8.3-debian, based from `favish/php-fpm:8.3-debian`.

## [8.2-debian] - 2026-05-21
- Add image for PHP-FPM 8.2-debian, based from `favish/php-fpm:8.2-debian`.

## [8.1-debian] - 2026-05-21
- Add image for PHP-FPM 8.1-debian, based from `favish/php-fpm:8.1-debian`.

## [6.0.1] - 2023-09-27
- Update circleci docker orb in attempt to resolve bug with update description

## [6.0.0] - 2023-09-27
- Update to favish/php-fpm:3.0.4 which upgrades PHP to 8.1

## [5.2.0] - 2022-06-28
- Dockerfile pulls image from image-php-fpm repo
- PHP 7.4

### History
This repo was previously included in a [mono repo](https://github.com/favish/docker-images) and the last published
tag with that repo was `cloud-command_drupal_4.0.0`. The GitHub Actions build process continues to publish versions to the same image
on [Dockerhub](https://hub.docker.com/repository/docker/favish/cloud-command-drupal). The first tag published with this repo is `5.0.0`.