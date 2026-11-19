# Patched PHP

`ghcr.io/effectivesloth/patched-php` — `linux/amd64` and `linux/arm64`.

| PHP | Debian tags | Alpine tags |
| --- | --- | --- |
| 7.4.33 | `7.4-cli-debian`, `7.4-fpm-debian` | `7.4-cli-alpine`, `7.4-fpm-alpine` |
| 8.0.30 | `8.0-cli-debian`, `8.0-fpm-debian` | `8.0-cli-alpine`, `8.0-fpm-alpine` |
| 8.1.34 | `8.1-cli-debian`, `8.1-fpm-debian` | `8.1-cli-alpine`, `8.1-fpm-alpine` |

Each tag also has a `<tag>-<git-commit>` tag.

Official [Dockerfiles](https://github.com/docker-library/php) with security
backports from [Remi's PHP source fork](https://github.com/remicollet/php-src-security)
applied before compilation, including the 19 November 2026 fixes from PHP 8.2.36.
Pinned sources:
[PHP 7.4](https://github.com/remicollet/php-src-security/tree/34a45b97de556bf436ed41b9ae2e10004973b339),
[PHP 8.0](https://github.com/remicollet/php-src-security/tree/7171342a9f14026653a34e1cf6029ca46217ee19),
[PHP 8.1](https://github.com/remicollet/php-src-security/tree/64a35bc319e15ab6a2670637bb125586d08537c1).
