# syntax=docker/dockerfile:1
FROM composer:2.11.4@sha256:872f2298b722b665f5f3e6d8589d77fdc37f509da946e6835e59d08b86d0f9d6 AS composer
FROM php:8.5-cli-alpine@sha256:c54fcd638019740b617a4cd28eb489d98bb09ee0f29c125e36a83391a9505a7a AS extensions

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

FROM php:8.5-cli-alpine@sha256:c54fcd638019740b617a4cd28eb489d98bb09ee0f29c125e36a83391a9505a7a
# Packages, all from Alpine's signed main/community repositories:
# - git, openssh-client, less, bash, bash-completion, unzip, tzdata: everyday
#   tools (curl is already in the base image). busybox's less lacks options
#   that git's pager uses, hence the real less. tzdata makes TZ work.
# - github-cli: the GitHub CLI (gh). Alpine's package is used instead of the
#   release tarball; see docs/maintenance.md for the comparison.
# - shadow: usermod/groupmod for updateRemoteUserUID.
# - libgcc, libstdc++: VS Code Server on Alpine.
# - icu-libs, icu-data-full, krb5-libs, libssl3, zlib: native libraries of the
#   .NET-based Live Share agent (ICU, Kerberos/GSSAPI, OpenSSL, zlib).
RUN --mount=type=secret,id=proxy_ca \
    set -eux; \
    if [ -f /run/secrets/proxy_ca ]; then export SSL_CERT_FILE=/run/secrets/proxy_ca; fi; \
    apk upgrade --no-cache; \
    apk add --no-cache \
        bash bash-completion git github-cli less openssh-client shadow tzdata unzip \
        libgcc libstdc++ \
        icu-data-full icu-libs krb5-libs libssl3 zlib; \
    addgroup -g 1000 vscode; \
    adduser -D -u 1000 -G vscode -s /bin/bash vscode; \
    mkdir -p /workspaces/devcontainer-php; \
    chown vscode:vscode /workspaces/devcontainer-php
COPY --from=extensions /usr/local/lib/php/extensions/ /usr/local/lib/php/extensions/
COPY --from=extensions /usr/local/etc/php/conf.d/ /usr/local/etc/php/conf.d/
COPY --from=composer /usr/bin/composer /usr/local/bin/composer
COPY --chmod=0644 .devcontainer/xdebug.ini /usr/local/etc/php/conf.d/zz-xdebug.ini

# Git defaults (/etc/gitconfig is the system config of Alpine's git) and the
# interactive shell additions (Alpine's /etc/bash/bashrc sources /etc/bash/*.sh).
COPY --chmod=0644 .devcontainer/shell/gitconfig /etc/gitconfig
COPY --chmod=0644 .devcontainer/shell/bashrc /etc/bash/devcontainer.sh
# github.com host keys: no trust-on-first-use prompt, and no silent acceptance
# of another key. Keys of other hosts go to the user's ~/.ssh/known_hosts.
COPY --chmod=0644 .devcontainer/ssh/ssh_known_hosts /etc/ssh/ssh_known_hosts

# /commandhistory is the mount point of the shell-history volume. A new named
# volume copies this directory's mode. It is world-writable with the sticky bit
# (like /tmp) because Dev Containers may change the user's UID to match the
# host, and that change only re-owns the home directory.
# gitconfig-ssh is /etc/gitconfig without the rule that turns github.com SSH
# remotes into HTTPS; GIT_CONFIG_SYSTEM can point to it to keep SSH.
RUN set -eux; \
    install -d -m 1777 /commandhistory; \
    install -d -m 0755 /etc/devcontainer; \
    cp /etc/gitconfig /etc/devcontainer/gitconfig-ssh; \
    git config --file /etc/devcontainer/gitconfig-ssh --remove-section url.https://github.com/; \
    chmod 0644 /etc/devcontainer/gitconfig-ssh
USER vscode
WORKDIR /workspaces/devcontainer-php
