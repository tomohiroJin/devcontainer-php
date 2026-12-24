# syntax=docker/dockerfile:1

# GitHub CLI (gh), built from the unmodified source of the official release.
# Alpine's github-cli package (2.106.0 in Alpine 3.25) and every gh release up
# to 2.107.0 contain golang.org/x/net v0.63.0, which has two High findings fixed
# in v0.64.0 (CVE-2026-97044, CVE-2026-97047). gh 2.108.0 pins x/net v0.64.0 in
# its own go.mod, so no dependency is changed here. Once Alpine's package ships
# gh >= 2.108.0 (x/net >= v0.64.0), return to it and drop this stage (see
# docs/maintenance.md). The tag is checked against its commit, go.sum (verified
# against the Go checksum database) pins every module, and the build fails if
# the source tree is modified or the binary's x/net is not the pinned version.
# CGO_ENABLED=0 makes a static binary, which runs on Alpine (musl).
# Dependabot updates the golang image digest but not GH_VERSION / GH_COMMIT.
FROM golang:1.27.5-trixie@sha256:9e90ede802d84ae4c908cea5ebd9751386bd5c925d94e51c45b38844341e4e50 AS gh-build
ARG GH_VERSION=2.108.0
ARG GH_COMMIT=2f28d66fec4786d7e0fe6e549407932b73435b81
ARG GH_XNET_VERSION=v0.64.0
# The optional CA secret supports managed HTTPS proxies without disabling TLS
# (git reads GIT_SSL_CAINFO, Go reads SSL_CERT_FILE).
RUN --mount=type=secret,id=proxy_ca \
    set -eux; \
    if [ -f /run/secrets/proxy_ca ]; then export GIT_SSL_CAINFO=/run/secrets/proxy_ca SSL_CERT_FILE=/run/secrets/proxy_ca; fi; \
    git clone --quiet --depth 1 --branch "v$GH_VERSION" https://github.com/cli/cli /src/gh; \
    cd /src/gh; \
    test "$(git rev-parse HEAD)" = "$GH_COMMIT"; \
    CGO_ENABLED=0 go build -trimpath \
        -ldflags "-s -w -X github.com/cli/cli/v2/internal/build.Version=$GH_VERSION" \
        -o /out/gh ./cmd/gh; \
    test -z "$(git status --porcelain)"; \
    /out/gh --version; \
    go version -m /out/gh > /tmp/gh-buildinfo; \
    grep -Eq "golang.org/x/net[[:space:]]+$GH_XNET_VERSION[[:space:]]" /tmp/gh-buildinfo; \
    grep -Eq "vcs.revision=$GH_COMMIT\$" /tmp/gh-buildinfo; \
    grep -Eq 'vcs.modified=false$' /tmp/gh-buildinfo; \
    grep -Eq 'CGO_ENABLED=0$' /tmp/gh-buildinfo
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
# - shadow: usermod/groupmod for updateRemoteUserUID.
# - libgcc, libstdc++: VS Code Server on Alpine.
# - icu-libs, icu-data-full, krb5-libs, libssl3, zlib: native libraries of the
#   .NET-based Live Share agent (ICU, Kerberos/GSSAPI, OpenSSL, zlib).
RUN --mount=type=secret,id=proxy_ca \
    set -eux; \
    if [ -f /run/secrets/proxy_ca ]; then export SSL_CERT_FILE=/run/secrets/proxy_ca; fi; \
    apk upgrade --no-cache; \
    apk add --no-cache \
        bash bash-completion git less openssh-client shadow tzdata unzip \
        libgcc libstdc++ \
        icu-data-full icu-libs krb5-libs libssl3 zlib; \
    addgroup -g 1000 vscode; \
    adduser -D -u 1000 -G vscode -s /bin/bash vscode; \
    mkdir -p /workspaces/devcontainer-php; \
    chown vscode:vscode /workspaces/devcontainer-php
COPY --from=extensions /usr/local/lib/php/extensions/ /usr/local/lib/php/extensions/
COPY --from=extensions /usr/local/etc/php/conf.d/ /usr/local/etc/php/conf.d/
COPY --from=composer /usr/bin/composer /usr/local/bin/composer
# GitHub CLI from the gh-build stage. Alpine's github-cli package also installed
# bash completion (github-cli-bash-completion); generate the same file here.
COPY --from=gh-build /out/gh /usr/local/bin/gh
RUN gh completion -s bash > /usr/share/bash-completion/completions/gh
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
