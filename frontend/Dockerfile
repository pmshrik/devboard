# Override these for local builds without a dhi.io login (see .env.example).
# Base image configuration
ARG NODE_REPOSITORY=dhi.io/node
ARG NODE_BUILD_VERSION=26-dev
ARG NODE_RUNTIME_VERSION=26

# Stage 1: Build
FROM ${NODE_REPOSITORY}:${NODE_BUILD_VERSION} AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

# OpenTelemetry configuration
ARG VITE_OTEL_ENABLED=false
ARG VITE_OTEL_ENVIRONMENT=dev
ARG VITE_APP_VERSION=dev

ENV VITE_OTEL_ENABLED=$VITE_OTEL_ENABLED \
    VITE_OTEL_ENVIRONMENT=$VITE_OTEL_ENVIRONMENT \
    VITE_APP_VERSION=$VITE_APP_VERSION

RUN npm run build

# Stage 2: Runtime
FROM ${NODE_REPOSITORY}:${NODE_RUNTIME_VERSION}

WORKDIR /app

COPY --from=build /app/dist ./dist

COPY --from=build /app/node_modules ./node_modules

COPY vite.preview.config.js ./vite.config.js

EXPOSE 4173

ENTRYPOINT ["node", "--no-warnings"]

CMD ["./node_modules/.bin/vite", "preview", "--host", "0.0.0.0", "--port", "4173"]