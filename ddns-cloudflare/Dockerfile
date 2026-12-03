ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base:3.24

# The DDNS engine: timothymiller/cloudflare-ddns, a static Rust binary.
# Copied from the upstream multi-arch image on GHCR, which resolves to the platform
# being built. Pinned by digest, as upstream moves the version tag along with
# each commit to its master branch until the next release.
FROM ghcr.io/timothymiller/cloudflare-ddns:2.3.1@sha256:7e43f85f03b94513d2f05d84ac0f39293e9d339e00b2d64b5cc7bf73e8429d94 AS cloudflare-ddns

# hadolint ignore=DL3006
FROM ${BUILD_FROM}

# Set Shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Setup Base
ARG BUILD_ARCH=amd64

# The engine has no runtime dependencies: it is statically linked and uses the
# CA certificates of the base image
COPY --from=cloudflare-ddns /cloudflare-ddns /usr/bin/cloudflare-ddns

# Copy Root Filesystem
COPY rootfs /

# Ensure correct permissions
RUN \
    chmod a+x /etc/s6-overlay/s6-rc.d/ddns-cloudflare/run \
    && chmod a+x /etc/s6-overlay/s6-rc.d/ddns-cloudflare/finish

# Build arguments
ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION

# Labels
LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="app" \
    io.hass.version=${BUILD_VERSION} \
    maintainer="MrEditor97 <dev@mreditor97.co.uk>" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="Home Assistant Apps" \
    org.opencontainers.image.authors="MrEditor97 <dev@mreditor97.co.uk>" \
    org.opencontainers.image.licenses="MIT AND GPL-3.0-only" \
    org.opencontainers.image.url="https://github.com/mreditor97/homeassistant-apps" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/master/README.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version=${BUILD_VERSION}
