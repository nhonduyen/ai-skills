# Template: Docker Support (React + Vite/CRA)

Use when adding Docker support to a React application. Produces a multi-stage build with a lightweight nginx Alpine image.

---

## Dockerfile (multi-stage, Alpine)

**File:** `Dockerfile`

```dockerfile
# ── Stage 1: Build ──────────────────────────────────────────────────────────
FROM node:20-alpine AS builder

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --frozen-lockfile

COPY . .
RUN npm run build

# ── Stage 2: Serve ──────────────────────────────────────────────────────────
FROM nginx:alpine AS runner

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

> **Why Alpine?** ~5 MB base image vs ~150 MB Debian. Use `node:20-alpine` to reduce attack surface and build time. If native modules fail to compile, switch to `node:20-slim` (Debian slim) instead.

---

## nginx.conf

**File:** `nginx.conf`

```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    # Serve static assets with long cache
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff2?)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        try_files $uri =404;
    }

    # SPA fallback — always serve index.html for client-side routes
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

---

## .dockerignore

**File:** `.dockerignore`

```
node_modules
dist
.git
.gitignore
*.md
.env*
.DS_Store
coverage
```

---

## docker-compose.yml (optional, for local dev)

**File:** `docker-compose.yml`

```yaml
services:
  app:
    build:
      context: .
      target: builder         # hot-reload dev target
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules     # anonymous volume — keep container's node_modules
    environment:
      - NODE_ENV=development
    command: npm run dev -- --host 0.0.0.0

  app-prod:
    build:
      context: .
      target: runner          # production nginx image
    ports:
      - "8080:80"
    profiles:
      - prod
```

---

## Cross-platform notes

| Concern | Guidance |
|---|---|
| **Line endings** | Add `.gitattributes` with `* text=auto eol=lf` to prevent CRLF issues in the container |
| **File permissions** | Avoid `chmod` in Dockerfile unless strictly needed; prefer `USER node` for non-root |
| **Env vars** | Never bake `.env` into the image — pass via `docker run -e` or `docker-compose` `environment` |
| **Paths** | Use forward slashes in all Docker `COPY`/`WORKDIR` instructions — Docker runs Linux |

---

## Integration steps

1. Copy `Dockerfile`, `nginx.conf`, and `.dockerignore` to the project root.
2. Add `.gitattributes` if missing: `echo "* text=auto eol=lf" > .gitattributes`
3. Build: `docker build -t [app-name]:latest .`
4. Run: `docker run -p 8080:80 [app-name]:latest`
5. Verify the app loads at `http://localhost:8080`.
