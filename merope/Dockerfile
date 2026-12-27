FROM node:22.24.0-alpine3.25

ARG BUILD_VERSION
ARG BUILD_ARCH
LABEL io.hass.type="app" io.hass.version="${BUILD_VERSION}" io.hass.arch="${BUILD_ARCH}"

COPY merope.cjs /merope.cjs

# It starts as root only to read its options, and goes on as the user "node" (src/setup.ts).
CMD ["node", "/merope.cjs"]
