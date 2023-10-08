Example configuration of docker-compose.override.yml which includes PostgreSQL server

```yaml
services:
  app:
    ports:
      - "8080:8080"
    environment:
      DB_HOST: postgres
      DB_PASSWORD: test
      AUTH_OPENID_CONFIGURATION_URL: "https://accounts.google.com/.well-known/openid-configuration"
      # CORS_ALLOWED_ORIGINS: "http://localhost"
      # GIN_MODE: release
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: test
    healthcheck:
      test: [ "CMD-SHELL", "pg_isready" ]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 5s
```