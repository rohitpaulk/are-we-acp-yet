# syntax=docker/dockerfile:1

FROM oven/bun:1 AS deps
WORKDIR /app

COPY package.json bun.lock ./
RUN bun install --frozen-lockfile

FROM oven/bun:1 AS build
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN bun run build

# The site is fully prerendered, so production only serves static files.
FROM nginx:alpine-slim AS runner

WORKDIR /app
ENV PORT=8080
# One worker is plenty here; "auto" starts one per host CPU.
RUN sed -i 's/^worker_processes.*/worker_processes 1;/' /etc/nginx/nginx.conf
COPY nginx.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist/client ./dist/client

EXPOSE 8080
