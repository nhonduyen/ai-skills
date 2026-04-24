# Template: Docker Support (.NET Core — Clean Architecture)

Use when adding Docker support to a .NET Core API project. Produces a multi-stage build using Alpine/slim images to minimise image size.

---

## Dockerfile (multi-stage, Alpine)

**File:** `Dockerfile`

```dockerfile
# ── Stage 1: Restore & Build ────────────────────────────────────────────────
FROM mcr.microsoft.com/dotnet/sdk:8.0-alpine AS build

WORKDIR /src

# Copy solution and project files first — layer-cache restore step
COPY *.sln ./
COPY src/[ProjectName].Domain/[ProjectName].Domain.csproj                   src/[ProjectName].Domain/
COPY src/[ProjectName].Application/[ProjectName].Application.csproj         src/[ProjectName].Application/
COPY src/[ProjectName].Infrastructure/[ProjectName].Infrastructure.csproj   src/[ProjectName].Infrastructure/
COPY src/[ProjectName].Api/[ProjectName].Api.csproj                         src/[ProjectName].Api/

RUN dotnet restore

# Copy remaining sources and publish
COPY src/ src/
RUN dotnet publish src/[ProjectName].Api/[ProjectName].Api.csproj \
    -c Release \
    -o /app/publish \
    --no-restore

# ── Stage 2: Runtime ─────────────────────────────────────────────────────────
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS runtime

# Non-root user for least-privilege execution
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

WORKDIR /app
COPY --from=build /app/publish .

EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080

ENTRYPOINT ["dotnet", "[ProjectName].Api.dll"]
```

> **Why Alpine?** `aspnet:8.0-alpine` is ~100 MB vs ~220 MB for the Debian variant. If globalization/ICU issues appear at runtime, either set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` or switch to `aspnet:8.0-slim`.

---

## .dockerignore

**File:** `.dockerignore`

```
**/.git
**/.gitignore
**/.vs
**/.vscode
**/bin
**/obj
**/*.user
**/TestResults
**/.env*
**/node_modules
```

---

## docker-compose.yml

**File:** `docker-compose.yml`

```yaml
services:
  api:
    build:
      context: .
      target: runtime
    ports:
      - "5000:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__DefaultConnection=Server=db;Database=[ProjectName];User Id=sa;Password=${DB_PASSWORD};TrustServerCertificate=true
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - MSSQL_SA_PASSWORD=${DB_PASSWORD}
    ports:
      - "1433:1433"
    healthcheck:
      test: ["CMD", "/opt/mssql-tools/bin/sqlcmd", "-S", "localhost", "-U", "sa", "-P", "${DB_PASSWORD}", "-Q", "SELECT 1"]
      interval: 10s
      retries: 10
    volumes:
      - sqldata:/var/opt/mssql

volumes:
  sqldata:
```

**File:** `.env` (create locally, never commit)

```
DB_PASSWORD=YourStrong@Passw0rd
```

---

## Cross-platform notes

| Concern | Guidance |
|---|---|
| **Line endings** | Add `.gitattributes` with `* text=auto eol=lf` to prevent CRLF script failures in container |
| **Paths in COPY** | Use forward slashes — Docker builds on Linux even when run on Windows |
| **Secrets** | Pass via environment variables or Docker secrets; never bake into image |
| **Globalization** | Set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` if the app doesn't need culture-specific formatting and you want minimal Alpine image |
| **Self-contained** | Add `--self-contained true -r linux-musl-x64` to `dotnet publish` if targeting Alpine without the `aspnet` runtime layer |

---

## Integration steps

1. Copy `Dockerfile`, `.dockerignore`, and `docker-compose.yml` to the solution root.
2. Replace all `[ProjectName]` placeholders with the actual project name.
3. Create a local `.env` file with `DB_PASSWORD`.
4. Run the stack: `docker compose up --build`
5. API available at `http://localhost:5000/swagger`.
6. To run migrations on first start, exec into the container:
   ```
   docker compose exec api dotnet ef database update
   ```
