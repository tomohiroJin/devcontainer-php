# syntax=docker/dockerfile:1
FROM composer:2.11.3@sha256:5b2137f112f939a92788ceb5e55f54859d9dbf467a44037cf7760bdda949f365 AS composer
FROM php:8.5-cli-alpine@sha256:e899a75c775804e5466dbd9c96b31f8b6c6ae2ddb053a8466223a0c32992ff8e AS extensions

ARG XDEBUG_VERSION=3.5.3
# The optional CA secret supports managed HTTPS proxies without disabling TLS.
RUN --mount=type=secret,id=proxy_ca \
    set -eux; \
    if [ -f /run/secrets/proxy_ca ]; then export CURL_CA_BUNDLE=/run/secrets/proxy_ca SSL_CERT_FILE=/run/secrets/proxy_ca; fi; \
    apk upgrade --no-cache; \
    apk add --no-cache $PHPIZE_DEPS linux-headers; \
    curl -fsSL "https://xdebug.org/files/xdebug-${XDEBUG_VERSION}.tgz" -o /tmp/xdebug.tgz; \
    echo 'f073de91bea046106abf4d6071c963ea71e58571df6ce58948ceca89d121cb2d  /tmp/xdebug.tgz' | sha256sum -c -; \
    mkdir /tmp/xdebug; \
    tar -xzf /tmp/xdebug.tgz -C /tmp/xdebug --strip-components=1; \
    cd /tmp/xdebug; \
    phpize; \
    ./configure --enable-xdebug; \
    make -j2; \
    make install; \
    docker-php-ext-enable xdebug; \
    rm -rf /tmp/xdebug /tmp/xdebug.tgz /var/cache/apk/*

FROM php:8.5-cli-alpine@sha256:e899a75c775804e5466dbd9c96b31f8b6c6ae2ddb053a8466223a0c32992ff8e
RUN --mount=type=secret,id=proxy_ca \
    set -eux; \
    if [ -f /run/secrets/proxy_ca ]; then export SSL_CERT_FILE=/run/secrets/proxy_ca; fi; \
    apk upgrade --no-cache; \
    apk add --no-cache git unzip bash shadow libstdc++; \
    addgroup -g 1000 vscode; \
    adduser -D -u 1000 -G vscode -s /bin/bash vscode; \
    mkdir -p /workspaces/devcontainer-php; \
    chown vscode:vscode /workspaces/devcontainer-php
COPY --from=extensions /usr/local/lib/php/extensions/ /usr/local/lib/php/extensions/
COPY --from=extensions /usr/local/etc/php/conf.d/ /usr/local/etc/php/conf.d/
COPY --from=composer /usr/bin/composer /usr/local/bin/composer
COPY --chmod=0644 .devcontainer/xdebug.ini /usr/local/etc/php/conf.d/zz-xdebug.ini
USER vscode
WORKDIR /workspaces/devcontainer-php
