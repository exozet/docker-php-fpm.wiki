We want to create a new version of this at a new location (under endavas organization).

# Simplifications

Some simplifications (to decrease compatibility issues):

1. only has to look good for 8.x upwards
2. does not need to be without breaking changes compared to exozet/php-fpm docker image
3. xdebug3 can be activated with XDEBUG_MODE, so no tag with -xdebug necessary anymore 
4. remove composer version 1

# Wishes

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
  * for automatic PR creation to upgrade to new minor versions (does work only for FROM images, not for apk packages)
  * daily security scanning
11. the php ini ability to set via environment variable could be pulled and generated for every .ini configuration via (`-n` for ignoring .ini files!)

```
php -n -r 'foreach (ini_get_all(null, true) as $key => $value) echo "$key=$value[global_value];\n";'
```

# Tag Structure

Proposal for the Tag-Structure for one Version 8.1.12:

* endava/php:8.1.12
* endava/php:8.1.12-alpine
* endava/php:8.1.12-root-alpine
* endava/php:8.1.12-sudo-alpine
* endava/php:8.1.12-ubuntu
* endava/php:8.1.12-root-ubuntu
* endava/php:8.1.12-sudo-ubuntu

# Entrypoint

* bash (*default*)
* start-cron
* unitd
* php-fpm

# Dockerfile Version

We can use latest version in FROM to make it possible for dependabot to see if we are on latest:

```
FROM php:8.1.0-fpm-alpine AS base
```

# Dockerfile Template

We could use a Dockerfile in like this way:

```
FROM php:8.1.0-fpm-alpine AS base

# IF $SUDO == "true"
RUN apk add --no-cache sudo
RUN sed -i 's/\/home\/www-data:\/sbin\/nologin/\/home\/www-data:\/bin\/bash/' /etc/passwd
RUN echo "www-data ALL = NOPASSWD: ALL" > /etc/sudoers.d/www-data'
# ENDIF
```

and when we are building the Dockerfile as a whole we generate the Dockerfile-sudo, Dockerfile-root from this. And dependabot can use the Dockerfile itself to see updates.


# Repo Structure

Approach #1 folder based

* a folder 8.1 with a Dockerfile

Approach #2 branch based)

* branch for each minor version (e.g. release/8.1)
* includes a Dockerfile

# Thoughts

Thoughts on realization of this topic:

1. there is a basic image for nginx unit php based on ubuntu at https://github.com/nginx/unit/blob/master/pkg/docker/Dockerfile.php8.1 (but non for alpine)
2. there is a nginx unit package at https://pkgs.alpinelinux.org/package/edge/community/x86/unit for alpine, with php support
3. alpine version of nginx unit depends on https://github.com/docker-library/php/pull/1355 to have embed api also available in cli
4. we could use abuild https://wiki.alpinelinux.org/wiki/Creating_an_Alpine_package and inspire by https://git.alpinelinux.org/aports/tree/community/unit/APKBUILD?id=0e1eed69c61637ff09c8d5756886dc4dac7f2fa6 for unit package and https://git.alpinelinux.org/aports/tree/community/php81/APKBUILD?id=0e1eed69c61637ff09c8d5756886dc4dac7f2fa6 for php81-embed
5. https://github.com/docker/build-push-action can be used for multi build
