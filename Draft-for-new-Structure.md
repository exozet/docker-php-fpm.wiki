We want to create a new version of this at a new location (under endavas organization).

**Update 2023/03/03: We made it. The new version is live and active at https://github.com/Endava/docker-php and https://hub.docker.com/r/endava/php**

# Finished! Todo List for the Draft

- [x] add LICENSE/CONTRIBUTING.md to each branch
- [x] add CODE_OF_CONDUCT.md to each branch
- [x] add FIXME also for php8.2 Dockerfile where we workaround limitiations of the current alpine:edge release for php8.2
- [x] create a new repo at https://github.com/exozet/draft-docker-php
- [x] create a process to generate release notes on tags https://github.com/exozet/draft-docker-php/blob/release/8.1/.github/workflows/release-notes.yml (example at https://github.com/exozet/draft-docker-php/releases/tag/8.1.13)
- [x] create process to build arm64+amd64 for each image https://github.com/exozet/draft-docker-php/blob/release/8.1/.github/workflows/ci.yml
- [x] build image entirely on alpine based packages https://github.com/exozet/draft-docker-php/blob/release/8.1/Dockerfile
- [x] add tests for apache2 + unitd https://github.com/exozet/draft-docker-php/tree/release/8.1/tests
- [x] add php-fpm binary
- [x] add test for php-fpm
- [x] upload quay.io https://quay.io/repository/exozet/draft-docker-php?tab=tags for public CVE scanning
   https://quay.io/repository/exozet/draft-docker-php/manifest/sha256:02be98bcefc37ddcc3a9bedc22f02fad75a3337b724e66a078aa08005df4ffc5?tab=vulnerabilities&fixable=true
  
<img width="969" alt="Bildschirmfoto 2023-01-08 um 14 56 55" src="https://user-images.githubusercontent.com/35926/211200109-eb2b5aa1-ae3d-44dd-a131-cfdcc61f6ef0.png">

- [x] upload github security https://github.com/exozet/draft-docker-php/security/code-scanning?query=is%3Aopen+branch%3Arelease%2F8.1
- [x] make release/* protected branches
- [x] do development of 8.1 in release/8.1 branch
- [x] create main branch with links to release branches https://github.com/exozet/draft-docker-php/tree/main
- [ ] add main/README.md info about how to create a new release
- [x] move the ci variables from ci.yaml to Dockerfile (as they are pinned anyways)
- [x] move php version into the Dockerfile
- [x] show php:version in github security https://github.com/exozet/draft-docker-php/security/code-scanning/16
- [x] add documentation for STOPSIGNAL for apache2/php-fpm/unitd to have "graceful" restarts (set default to SIGTERM!)
- [x] ❓ add cron for security scan each day at 12:00 -> added but need to test https://github.com/exozet/draft-docker-php/blob/main/.github/workflows/security-scan.yml
- [x] add start-cron helper
- [x] add test for start cron helper
- [x] add documentation for running unitd/apache2
- [ ] add documentation for running fpm
- [ ] add documentation for sudo or root execution
- [x] add an `-unit`, `-fpm`, `-apache2` suffix which includes the apache2, fpm and unit commands and the stopsignal set for graceful
- [ ] ❓ decide how we do php:8.1 (so fallback to latest 8.1.13 or later) in build process
- [x] make custom build process for php8.2 also working for arm
- [x] make it possible to run unit/apache2/fpm as non-root
- [ ] validate phpinfo differences
  - [x] short_open_tag is now off, was on -> as default is "On" and other images have it, too -> we made it configurable via `PHP_SHORT_OPEN_TAG` but turn it on
  - [x] fileinfo extension missing -> added
  - [x] ftp extension missing -> added
  - [x] MHASH support in hash extension missing -> we ignore this. mhash is deprecated and shall be replaced with hash https://www.php.net/manual/de/book.mhash.php 
  - [ ] iconv implementation is unknown
  - [x] gd extension has now AVIF Support -> is ok!
  - [x] igbinary extension is now available -> is ok!
  - [x] memcached extension has now sasl support, igbinary support and json support enabled  -> is ok!
  - [ ] default memcached.serializer is now igbinary was php before
  - [ ] mysqli.default_socket changed from no value to /run/mysqld/mysqld.sock
  - [x] PDO drivers is mysql, lacks sqlite, mysql -> added
  - [x] pdo_pgsql extension missing -> added
  - [x] posix extension missing -> added
  - [x] protobuf extension is now available -> is ok!
  - [ ] readline Readline library changed from 8.2 to EditLine wrapper
  - [ ] redis has now igbinary as serializer
  - [x] simplexml extension is missing -> added
  - [x] sodium extension is missing -> added
  - [x] sqlite3 extension is missing -> added
  - [x] tokenizer extension is missing -> added
  - [x] xmlreader/xmlwriter extension is missing -> added
- [x] use quay.io/endava/php instead of quay.io/exozet/draft-docker-php https://github.com/exozet/draft-docker-php/commit/c271cc85b7d8601fbc581352e74199f0bc231bda https://github.com/exozet/draft-docker-php/commit/c9e9237874fc21312f0dcd47e311fb06ae7d165e  https://github.com/exozet/draft-docker-php/commit/2713f07d96343cb42d748147554a04588de5bf6e
- [x] remove "POC" text from README.md
- [x] remove POC description from github project description
- [x] setup endava/php docker repository
- [x] use endava/php as target for ci/cd process
   - [x] main https://github.com/exozet/draft-docker-php/commit/1a2b93fbd39463383459ea0fac690346e5732ea1
   - [x] php 8.0 https://github.com/exozet/draft-docker-php/commit/b8ff459b10bceed01c5b7ac3251d0d42caa0cd1c
   - [x] php 8.1 https://github.com/exozet/draft-docker-php/commit/8875f7735ab3078b297ed1cc77e76271aadaa755
   - [x] php 8.2 https://github.com/exozet/draft-docker-php/commit/e7adfaf2310fa1582e9e1a8947e1366194f27fd9
- [x] migrate existing php versions to endava/php on docker hub
- [ ] migrate existing php versions to endava/php on quay.io
- [x] add a useful description to the docker hub at https://hub.docker.com/r/endava/php
- [x] move project to endava/php on github https://github.com/Endava/docker-php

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
12. autogenerate the extensions versions for the README.md (e.g. https://github.com/exozet/draft-docker-php/releases/tag/8.1.13)

```php
$extensionNames = get_loaded_extensions();
sort($extensionNames);

foreach ($extensionNames as $extensionName) {
	$ext = new ReflectionExtension($extensionName);
	echo " o $extensionName " . $ext->getVersion() . PHP_EOL;
}
```


# Tag Structure

Proposal for the Tag-Structure for one Version 8.1.16:

* endava/php:8.1.16
* endava/php:8.1.16-unit
* endava/php:8.1.16-apache2
* endava/php:8.1.16-fpm


# Entrypoint

* php (*default*)
* start-cron
* unitd (for nginx unit)
* httpd (for apache2)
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

Proposal to go for #2 Branch Based:

* we use the branch based approach
* the Dockerfile can be significant different
* we can make branches stale as soon as EOL of the php version is reached
* main branch shall be used to document the availability in each of the branches and it's current state

# Base for the Image

We figured 3 different ways to create a base for the image:

* PHPBASE: Base debian+alpine version on the official one at https://hub.docker.com/_/php/
    * Advantages
        * has alpine and debian based variant
    * Disadvantages
        * lacks nginx unit variant (can be fixed for debian, but unfixable for alpine due to embed won't be added at https://github.com/docker-library/php/pull/1355#issuecomment-1352087633)
        * lacks apache variant on alpine
* PHPBASECOMPILEEMBED: Base debian+alpine version on the official one at https://hub.docker.com/_/php/ but patch the alpine build for -embed support
    * Advantages
        * makes nginx unit variant possible
    * Disadvantages
        * custom compilation
* ALPINEPACKAGES: Base it on official alpine repository and packages
    * Advantages
        * docker-php-ext-configure + docker-php-ext-install and so on are not necessary anymore
        * apache2 and nginx unit exist as package
        * latest unit:
            * 1.29.0-r0 in edge
            * 1.28.0-r0 in 3.17
            * 1.26.1-r3 in 3.16
            * 1.26.1-r0 in 3.15
            * 1.23.0-r1 in 3.14
            * 1.22.0-r0 in 3.13
            * 1.17.0-r2 in 3.12
            * 1.12.0-r1 in 3.11
            * 1.8.0-r3 in 3.10
            * 1.6-r0 in 3.9
            * 1.2-r0 in 3.8
        * latest unit-php7 (starting 3.8 until 3.15)
        * latest unit-php8 (only in 3.16)
        * latest unit-php81 (starting 3.17)
        * latest php82 (8.2.0-r0 in edge)
        * latest php81 (8.1.13-r0 in 3.16)
        * latest php8 (8.0.26-r0 in 3.16, 8.0.25-r0	 in 3.15, 8.0.24-r0	 in 3.14, 8.0.13-r0	 in 3.13)
        * latest php7 (7.4.33-r0 in 3.15, 7.4.26-r0 in 3.14, 7.3.33-r0 in 3.12, 7.3.22-r0 in 3.11, 7.3.14-r0 in 3.10, 7.2.33-r0 in 3.9, 7.2.26-r0 in 3.8, 7.1.33-r0 in 3.7, 7.1.17-r0	in 3.6, 7.0.33-r0 in 3.5)
        * latest php5 (5.6.40-r0 in 3.6, 5.6.40-r0	in 3.5,  5.6.36-r0	 in 3.4)
        * latest php82-pecl-protobuf (3.21.12-r0 in edge community)
        * latest php81-pecl-protobuf (starting 3.17)
        * latest php8-pecl-protobuf (starting in 3.15 until 3.16)
        * latest php7-pecl-protobuf (starting in 3.10 until 3.16)
        * latest php82-pecl-grpc+php81-pecl-grpc+php8-pecl-grpc+php7-pecl-grpc (1.51.1-r0 in edge testing)
    * Disadvantages
        * different to the official debian / alpine image
        * alpine repositories have old `patch` versions of x.y.PATCH available (only latest!)

# scan images for sbom

```console
$ trivy image --format cyclonedx --output result.json endava/php:8.1.12
```

# stopsignal directive

The signal for shutting down the process is depend on the process type. Thus we might need to define which of them fits best.

| command | SIGQUIT   | SIGTERM   | SIGINT      | SIGWINCH | Link                                                                                                    |
|---------|:----------|-----------|-------------|----------|---------------------------------------------------------------------------------------------------------|
| php-fpm | graceful  | immediate | immediate   |          | https://github.com/php/php-src/blob/17baa87faddc2550def3ae7314236826bc1b1398/sapi/fpm/php-fpm.8.in#L163 |
| apache2 |           | immediate |             | graceful | https://httpd.apache.org/docs/2.4/en/stopping.html                                                      |
| unitd   | graceful  | immediate | immediate   |          | https://github.com/nginx/unit/blob/f67a01b88fd7c7057767e18a3dd06c24e94c8aa8/src/nxt_main_process.c#L66  |

# Thoughts

Thoughts on realization of this topic:

1. there is a basic image for nginx unit php based on ubuntu at https://github.com/nginx/unit/blob/master/pkg/docker/Dockerfile.php8.1 (but non for alpine)
2. there is a nginx unit package at https://pkgs.alpinelinux.org/package/edge/community/x86/unit for alpine, with php support
3. alpine version of nginx unit depends on https://github.com/docker-library/php/pull/1355 to have embed api also available in cli
4. we could use abuild https://wiki.alpinelinux.org/wiki/Creating_an_Alpine_package and inspire by https://git.alpinelinux.org/aports/tree/community/unit/APKBUILD?id=0e1eed69c61637ff09c8d5756886dc4dac7f2fa6 for unit package and https://git.alpinelinux.org/aports/tree/community/php81/APKBUILD?id=0e1eed69c61637ff09c8d5756886dc4dac7f2fa6 for php81-embed
5. https://github.com/docker/build-push-action can be used for multi build
6. release schedule alpine and end of life https://alpinelinux.org/releases/
7. release schedule and end of life php https://www.php.net/supported-versions.php




