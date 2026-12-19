# Based on Renovate image
FROM ghcr.io/renovatebot/renovate:45.43.8

# Become root
USER 0

# containerbase's Java prepare step, which runs when the base image is built,
# appends `export ANDROID_HOME=${ANDROID_HOME-~/.android-sdk}` to its global env
# file, which every shell sources via BASH_ENV. That directory has no SDK APIs, and
# rules_android's android_sdk_repository fails on an SDK with no APIs. When
# ANDROID_HOME is unset, it creates a harmless stub instead. Drop the export.
# The grep fails the build if the export is no longer in this file, so a
# containerbase change that moves it does not silently bring the bug back.
RUN grep -q ANDROID_HOME /usr/local/etc/env \
    && sed -i '/ANDROID_HOME/d' /usr/local/etc/env

# Install apt deps
RUN install-apt clang
RUN install-apt default-jdk

# BEGIN: Install Recent Go

ARG GO_VERSION=1.21.0

ENV GO_VERSION=$GO_VERSION

RUN set -e; \
    ARCH_NAME="$(dpkg --print-architecture)"; \
    url=; \
    case "${ARCH_NAME##*-}" in \
        'amd64') \
            OS_ARCH_SUFFIX=''; \
            ;; \
        'arm64') \
            OS_ARCH_SUFFIX='-aarch64'; \
            ;; \
        *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;; \
    esac; \
    GO_BIN_URL="https://go.dev/dl/go${GO_VERSION}.linux-${ARCH_NAME}.tar.gz" \
    && export GO_DOWNLOAD="$(mktemp -d)" \
    && cd "${GO_DOWNLOAD}" \
    && curl -fsSL "$GO_BIN_URL" -o go.tar.gz \
    && tar -xzf go.tar.gz --directory /usr/local \
    && rm -rf "${GO_DOWNLOAD}"

ENV PATH="${PATH}:/usr/local/go/bin"

# END: Install Recent Go

# BEGIN: Install Swift

# Prerequisites
RUN install-apt libicu-dev 
RUN install-apt build-essential 
RUN install-apt pkg-config

# Inspired by https://github.com/swiftlang/swift-docker/blob/main/6.4/ubuntu/24.04/Dockerfile
# NOTE: When copying over the latest code, do not install/uninstall curl. It is
# already part of the base image. Also, it is used later in the build.

# NOTE: SWIFT_PLATFORM must track the base image's Ubuntu release. The Renovate
# image is built on containerbase (renovate -> renovatebot/base-image ->
# containerbase/sidecar -> containerbase/ubuntu:24.04). The RUN below asserts
# the two agree, so a base image bump to a new Ubuntu release fails the build
# rather than silently installing a mismatched toolchain.
#
# Separately, the toolchain must be at least 6.2 so that the post-upgrade tasks
# can parse `swift-tools-version: 6.2` manifests.

# pub   rsa4096 2024-09-16 [SC] [expires: 2026-09-16]
#      52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# uid           [ unknown] Swift 6.x Release Signing Key <swift-infrastructure@forums.swift.org>
#
# NOTE: As of 2026-09-19, this key has expired and upstream has not published an
# extension. The build still passes: `gpg --verify` exits 0 for a good signature
# from an expired key and only prints "Note: This key has expired!". Update the
# key when swift-docker does.
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
ARG SWIFT_PLATFORM=ubuntu24.04
ARG SWIFT_BRANCH=swift-6.4.0-release
ARG SWIFT_VERSION=swift-6.4.0-RELEASE
ARG SWIFT_WEBROOT=https://download.swift.org

ENV SWIFT_SIGNING_KEY=$SWIFT_SIGNING_KEY \
    SWIFT_PLATFORM=$SWIFT_PLATFORM \
    SWIFT_BRANCH=$SWIFT_BRANCH \
    SWIFT_VERSION=$SWIFT_VERSION \
    SWIFT_WEBROOT=$SWIFT_WEBROOT

# Fail loudly if SWIFT_PLATFORM no longer matches the base image's Ubuntu
# release. Swift tarballs are built per Ubuntu release; a mismatch would install
# a toolchain against the wrong glibc, which surfaces as a confusing runtime
# failure inside a Renovate post-upgrade task rather than a build failure here.
RUN . /etc/os-release \
    && [ "$VERSION_ID" = "${SWIFT_PLATFORM#ubuntu}" ] \
    || { \
        echo >&2 "error: SWIFT_PLATFORM=$SWIFT_PLATFORM does not match base image Ubuntu $VERSION_ID"; \
        exit 1; \
    }

RUN set -e; \
    ARCH_NAME="$(dpkg --print-architecture)"; \
    case "${ARCH_NAME##*-}" in \
        'amd64') \
            OS_ARCH_SUFFIX=''; \
            ;; \
        'arm64') \
            OS_ARCH_SUFFIX='-aarch64'; \
            ;; \
        *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;; \
    esac; \
    SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX" \
    && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz" \
    && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig" \
    # - Download the GPG keys, Swift toolchain, and toolchain signature, and verify.
    && export GNUPGHOME="$(mktemp -d)" \
    && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig \
    && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY" \
    && gpg --batch --verify swift.tar.gz.sig swift.tar.gz \
    # - Unpack the toolchain, set libs permissions, and clean up.
    && tar -xzf swift.tar.gz --directory / --strip-components=1 \
    && chmod -R o+r /usr/lib/swift \
    && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz

# END: Install Swift

# A Bazel server stays up for three hours after its last command by default,
# and every workspace gets its own. On each branch, Renovate's `bazel mod deps`
# artifact update runs once for every updated MODULE.bazel that has a
# MODULE.bazel.lock beside it, so a wide upgrade in a repo with many example
# workspaces leaves dozens of idle JVMs resident, which starves the GitHub
# runner. Have each server exit shortly after its last command. Renovate fixes
# that command line, so set this in the system bazelrc, which every Bazel
# invocation reads.
RUN echo 'startup --max_idle_secs=15' >> /etc/bazel.bazelrc

# Back to less privileged user
# ubuntu user (12021) according to 
# https://github.com/renovatebot/renovate/blob/1ea20d5285511da18258177b893ac461df718f9f/tools/docker/Dockerfile#L121C6-L121C11
USER ubuntu

# BEGIN: Install Bazelisk

ARG BAZELISK_VERSION=v1.26.0

ENV BAZELISK_VERSION=$BAZELISK_VERSION

# RUN npm install -g @bazel/bazelisk
RUN set -e -x; \
    ARCH_NAME="$(dpkg --print-architecture)"; \
    case "${ARCH_NAME##*-}" in \
        'amd64') \
            OS_ARCH_SUFFIX='-amd64'; \
            ;; \
        'arm64') \
            OS_ARCH_SUFFIX='-arm64'; \
            ;; \
        *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;; \
    esac; \
    BAZELISK_BIN=/usr/local/bin/bazelisk \
    BAZELISK_URL="https://github.com/bazelbuild/bazelisk/releases/download/${BAZELISK_VERSION}/bazelisk-linux${OS_ARCH_SUFFIX}" \
    && pwd \
    && curl -fsSL "${BAZELISK_URL}" -o "${BAZELISK_BIN}" \
    && chmod +x "${BAZELISK_BIN}"

# END: Install Bazelisk

# Set required environment variables
ENV CC=clang

# Fail the build if a shell running as the runtime user still sees
# ANDROID_HOME. bash sources BASH_ENV, so this catches an export from anywhere
# containerbase loads. bash exits 0 even when BASH_ENV has a syntax error, so
# any stderr output also fails the build. That catches a syntax error the
# ANDROID_HOME removal above might leave in the env file.
RUN bash -c env > /tmp/runtime-env 2> /tmp/runtime-env.err \
    && { ! test -s /tmp/runtime-env.err || { cat /tmp/runtime-env.err >&2; false; }; } \
    && ! grep -q '^ANDROID_HOME=' /tmp/runtime-env \
    && rm /tmp/runtime-env /tmp/runtime-env.err

# Use the entrypoint from the Renovate image
