---
name: dockerfile
description: Writes and reviews Dockerfiles and Docker Compose files. Covers multi-stage builds, small base images, layer caching and BuildKit cache mounts, .dockerignore, running as a non-root user, pinned versions, healthchecks, secrets at build time, and Compose services, volumes, networks, depends_on and environment handling. Use when a user shares a Dockerfile or compose.yaml (docker-compose.yml), asks to shrink an image, speed up docker build, fix a container running as root, or review container setup for production.
---

# Dockerfile and Compose

Helps write images that build fast, stay small, run as non-root, and keep secrets out of layers.

## When to use

- Writing a Dockerfile for a new service.
- Reviewing an existing Dockerfile or Compose file.
- Builds are slow or images are large.
- Setting up local development with Compose.

## When not to use

- Kubernetes manifests or Helm (separate concern).
- Hardening the Docker host or daemon.

## Before you start

- Language, runtime version and package manager (lockfile present?).
- Docker version and whether BuildKit is on (default in current Docker Engine and Desktop). Check `docker version` and the Dockerfile reference for syntax support.
- Target architecture (amd64, arm64) and where the image runs.
- Secrets needed at build or run time. Never put them in `ENV`, `ARG` or a copied file.

## Workflow

1. **Multi-stage build.** Build tools stay in the builder stage; the final stage gets only runtime files. Example for Node:

   ```dockerfile
   # syntax=docker/dockerfile:1
   FROM node:22-bookworm-slim AS deps
   WORKDIR /app
   COPY package.json package-lock.json ./
   RUN --mount=type=cache,target=/root/.npm npm ci

   FROM deps AS build
   COPY . .
   RUN npm run build && npm prune --omit=dev

   FROM node:22-bookworm-slim AS runtime
   ENV NODE_ENV=production
   WORKDIR /app
   COPY --from=build --chown=node:node /app/node_modules ./node_modules
   COPY --from=build --chown=node:node /app/dist ./dist
   USER node
   EXPOSE 3000
   HEALTHCHECK --interval=30s --timeout=3s CMD node dist/healthcheck.js || exit 1
   CMD ["node", "dist/server.js"]
   ```

   Pick the tag that matches the user's runtime version.

2. **Cache order.** Copy dependency manifests and install first, then copy source. Changing code then does not reinstall dependencies.

3. **.dockerignore.** Exclude `.git`, `node_modules`, build output, local env files, test data and logs. This shrinks context and keeps secrets out.

4. **Base images.** Prefer slim or distroless images for runtime; Alpine uses musl, which can break some native packages. Pin a version tag; pin a digest (`image@sha256:...`) for reproducible production builds and update it on purpose.

5. **Non-root.** Use an existing user (`node`, `nobody`) or create one: `RUN useradd --system --uid 10001 app` then `USER 10001`. Files the app writes need the right ownership.

6. **Package installs.** Combine update and install in one `RUN`, skip recommended packages, and clean lists:

   ```dockerfile
   RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates \
       && rm -rf /var/lib/apt/lists/*
   ```

7. **Build-time secrets** with BuildKit secret mounts:

   ```dockerfile
   RUN --mount=type=secret,id=npm_token NPM_TOKEN=$(cat /run/secrets/npm_token) npm ci
   ```

   Build with `docker build --secret id=npm_token,env=NPM_TOKEN .` (check the docs for the source forms your Docker version supports).

8. **CMD and signals.** Use exec form (`["node", "server.js"]`) so the process gets SIGTERM. Add an init (`docker run --init` or `init: true` in Compose) if the app spawns children.

9. **Compose file** (`compose.yaml`):

   ```yaml
   services:
     api:
       build: .
       ports: ["3000:3000"]
       env_file: .env
       depends_on:
         db:
           condition: service_healthy
     db:
       image: postgres:17
       environment:
         POSTGRES_PASSWORD_FILE: /run/secrets/db_password
       secrets: [db_password]
       volumes: [dbdata:/var/lib/postgresql/data]
       healthcheck:
         test: ["CMD-SHELL", "pg_isready -U postgres"]
         interval: 5s
   volumes:
     dbdata:
   secrets:
     db_password:
       file: ./secrets/db_password.txt
   ```

   Keep `.env` and secret files out of Git. The top-level `version:` key is obsolete in the Compose Specification.

10. **Verify.** `docker build -t app:test .`, `docker image ls app:test` for size, `docker history app:test` for large layers, `docker run --rm app:test id` to confirm non-root. Run a vulnerability scanner if one is available (for example Docker Scout or Trivy).

## Checks / Common mistakes

- `COPY . .` before installing dependencies breaks caching.
- Secrets in `ARG` or `ENV` remain in image history.
- `latest` tags make builds change without notice.
- `apt-get update` in its own layer leads to stale package lists.
- Shell-form `CMD` keeps PID 1 as `sh`, which may not forward signals.
- Compose `depends_on` without a health condition only waits for start, not readiness.

## Output

- The Dockerfile, `.dockerignore` and Compose file.
- Image size before and after, and a review list of issues fixed.
- Build and run commands to reproduce.
