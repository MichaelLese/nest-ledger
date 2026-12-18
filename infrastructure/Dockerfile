FROM node:22-bookworm-slim AS dependencies
WORKDIR /app
COPY package.json package-lock.json ./
COPY app/package.json ./app/package.json
# Skip lifecycle scripts: npm in this image would otherwise run better-sqlite3's
# install script, which needs a build toolchain. better-sqlite3 13.x ships
# bundled prebuilds, so scripts are unnecessary.
RUN npm ci --ignore-scripts

FROM dependencies AS build
COPY app ./app
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

FROM node:22-bookworm-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production NEXT_TELEMETRY_DISABLED=1 HOSTNAME=0.0.0.0 PORT=3000
COPY --from=build --chown=node:node /app/app/.next/standalone ./
COPY --from=build --chown=node:node /app/app/.next/static ./app/.next/static
# The isolated SDK child loads native/runtime assets outside Next's module graph.
COPY --from=dependencies --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/app/scripts ./app/scripts
USER node
EXPOSE 3000
CMD ["node", "app/server.js"]
