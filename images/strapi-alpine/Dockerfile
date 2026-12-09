# check=skip=InvalidDefaultArgInFrom
# BASE
ARG NODE_VERSION=24
# The base image is pinned by digest. There is deliberately no default: the
# build passes release-versions/node-alpine-digest.txt, and a build without it
# fails instead of silently floating on the tag.
ARG NODE_DIGEST
ARG STRAPI_VERSION=5.52.2

FROM node:${NODE_VERSION}-alpine@${NODE_DIGEST}
ARG NODE_VERSION
ARG NODE_DIGEST
ARG STRAPI_VERSION
ARG VCS_REF=unknown
ARG BUILD_DATE
ENV STRAPI_VERSION=${STRAPI_VERSION}

LABEL org.opencontainers.image.title="Strapi (Alpine)" \
      org.opencontainers.image.description="Strapi v5 on Alpine — creates a new project on first boot or runs an existing one mounted at /srv/app." \
      org.opencontainers.image.version="${STRAPI_VERSION}" \
      org.opencontainers.image.revision="${VCS_REF}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.url="https://hub.docker.com/r/dockerha08/strapi" \
      org.opencontainers.image.source="https://github.com/mainman94/docker-strapi" \
      org.opencontainers.image.documentation="https://github.com/mainman94/docker-strapi/blob/main/images/strapi-alpine/README.md" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.vendor="mainman94" \
      org.opencontainers.image.base.name="docker.io/library/node:${NODE_VERSION}-alpine" \
      org.opencontainers.image.base.digest="${NODE_DIGEST}"

# Patch OS packages (CVE hygiene)
RUN apk upgrade --no-cache

# Patch npm's bundled deps (CVE hygiene: npm vendors these below their fix
# versions — pin npm, then drop fixed tarballs over its vendored copies;
# `npm install` inside npm's own tree would instead try to reconcile npm's
# whole internal workspace and fail). Every version is exact, so a rebuild
# installs what was reviewed rather than whatever the registry serves that
# day. Renovate bumps both lines (see renovate.json).
# renovate: datasource=npm depName=npm
ARG NPM_VERSION=12.2.3
ARG NPM_PATCHES="undici@6.29.2 tar@7.5.24 ip-address@10.7.7 brace-expansion@5.1.4 postcss-selector-parser@7.2.1 glob@14.0.9 minimatch@11.0.12 path-scurry@3.0.3 @isaacs/nonrecursive-glob-match@1.1.0"
RUN npm install -g "npm@${NPM_VERSION}" && \
    NPM_DIR="$(npm root -g)/npm/node_modules" && \
    TMP="$(mktemp -d)" && \
    # Pack all before swapping any: a swapped package can need another one
    # (glob 14 needs path-scurry 3) and npm itself breaks in between.
    npm pack --pack-destination "${TMP:?}" ${NPM_PATCHES} && \
    for spec in ${NPM_PATCHES}; do \
      pkg="${spec%@*}" && \
      case "$pkg" in @*/*) s="${pkg#@}" && name="${s%%/*}-${s#*/}" ;; *) name="$pkg" ;; esac && \
      tgz="$name-${spec##*@}.tgz" && \
      rm -rf "${NPM_DIR:?}/$pkg" && mkdir -p "${NPM_DIR:?}/$pkg" && \
      tar -xzf "$TMP/$tgz" -C "${NPM_DIR:?}/$pkg" --strip-components=1 || exit 1; \
    done && \
    rm -rf "${TMP:?}"

EXPOSE 1337

# uid/gid pinned to what `adduser -S` has always assigned here, so existing
# volumes stay writable and bind mounts can be prepared for a known owner.
# busybox 1.37.0-r32 ships a klogd account on exactly 100:101; it owns no
# files and nothing runs klogd here, so it goes rather than the pinned ids.
RUN if getent passwd klogd >/dev/null; then deluser klogd; fi && \
    if getent group klogd >/dev/null; then delgroup klogd; fi && \
    addgroup -S -g 101 appuser && adduser -S -u 100 -G appuser appuser && \
    mkdir -p /srv/app && chown appuser:appuser -R /srv/app

WORKDIR /srv/app
VOLUME /srv/app

COPY --chown=appuser:appuser docker-entrypoint.sh /usr/local/bin/
RUN chmod 755 /usr/local/bin/docker-entrypoint.sh

USER appuser

# Strapi answers /_health with 204 once it is up. The long start period
# covers the first boot, which scaffolds a project and builds the admin panel.
HEALTHCHECK --interval=30s --timeout=5s --start-period=10m --retries=3 \
  CMD ["node", "-e", "fetch('http://127.0.0.1:1337/_health').then(r => process.exit(r.ok ? 0 : 1), () => process.exit(1))"]

ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["strapi"]
