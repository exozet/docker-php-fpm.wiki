We want to create a new version of this at a new location (under endavas organization).

Some simplifications (to decrease compatibility issues):

1. only has to look good for 8.x upwards
2. does not need to be without breaking changes compared to exozet/php-fpm docker image
3. xdebug3 can be activated with XDEBUG_MODE, so no overriding xdebug.ini file necessary anymore

Wishes:

1.  an alpine and debian based image ✅ 
2.  the possibility to run php-fpm in combination with nginx (like we do so far) ✅ 
3.  the possibility to run nunit https://docs.nunit.org/ ✅ 
4.  start-cron binary for docker-compose like setups for cronjobs ✅ 
5.  non-sudo/non-root version with www-data user ✅ 
6.  sudo version with www-data user and sudo rights ✅ 
7.  root version with root user ✅ 
8.  use environment variables to configure php.ini values ✅
9.  arm64/amd64 image ✅
10. use dependabot or similar feature:
>  1. for automatic PR creation to upgrade to new minor versions
>  1. daily security scanning

Proposal for the Tag-Structure for one Version 8.1.12:

* endava/php:8.1.12
* endava/php:8.1.12-alpine
* endava/php:8.1.12-root-alpine
* endava/php:8.1.12-sudo-alpine
* endava/php:8.1.12-ubuntu
* endava/php:8.1.12-root-ubuntu
* endava/php:8.1.12-sudo-ubuntu

Entrypoint:

* bash (*default*)
* start-cron
* unitd
* php-fpm


Thoughts on realization of this topic:

1. there is a basic image for nginx unit php based on ubuntu at https://github.com/nginx/unit/blob/master/pkg/docker/Dockerfile.php8.1 (but non for alpine)
2. there is a nginx unit package at https://pkgs.alpinelinux.org/package/edge/community/x86/unit for alpine, but without language support
