# Todo API

A REST API for managing todo items, built with Spring Boot and PostgreSQL (Neon), and deployed to an Oracle Cloud VM with GitHub Actions.

## Tech stack

- Java 17
- Spring Boot 4 (Web MVC, Data JPA, Validation)
- PostgreSQL (Neon)
- Swagger UI (springdoc-openapi)
- Maven

## Run locally

You need JDK 17 and a PostgreSQL database.

```bash
git clone https://github.com/fazilhusen/spring-online.git
cd spring-online

export SPRING_DATASOURCE_URL='jdbc:postgresql://HOST/DBNAME?sslmode=require'
export SPRING_DATASOURCE_USERNAME='your-username'
export SPRING_DATASOURCE_PASSWORD='your-password'

# Logs go to /var/log/springboot-api by default; use a local folder instead
export LOGGING_FILE_NAME=logs/app.log

./mvnw spring-boot:run
```

The app starts on port 8080. Tables are created or updated automatically on startup.

## API documentation

- Swagger UI: http://localhost:8080/swagger-ui.html
- OpenAPI JSON: http://localhost:8080/api-docs

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/todos` | Create a todo |
| GET | `/api/todos` | List todos (optional `?status=`) |
| GET | `/api/todos/{id}` | Get one todo |
| PUT | `/api/todos/{id}` | Update a todo |
| PATCH | `/api/todos/{id}/status?status=` | Change only the status |
| DELETE | `/api/todos/{id}` | Delete one todo |
| DELETE | `/api/todos` | Delete all todos |

Status values: `PENDING`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`.

`title` is required (up to 100 characters). `description` is optional (up to 500 characters).

### Example

```bash
curl -X POST http://localhost:8080/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Write README","description":"Document the API","status":"PENDING"}'
```

## Deployment

Every push to `main` runs `.github/workflows/deploy.yml`, which builds the JAR (tests are skipped), copies it to the VM and restarts the `myapp` systemd service.

### GitHub secrets

Add these to the `api fazilhusen` environment:

| Secret | Value |
|--------|-------|
| `VM_HOST` | Public IP or hostname of the VM |
| `VM_SSH_KEY` | Private SSH key for the `ubuntu` user |

### VM setup

1. Install Java 17.
2. Create the folders:

   ```bash
   mkdir -p /home/ubuntu/apps
   sudo mkdir -p /var/log/springboot-api
   sudo chown ubuntu:ubuntu /var/log/springboot-api
   ```

3. Create `/etc/myapp.env` (mode `600`) with the three `SPRING_DATASOURCE_*` variables.
4. Create `/etc/systemd/system/myapp.service`:

   ```ini
   [Unit]
   Description=My Spring Boot App
   After=network.target

   [Service]
   User=ubuntu
   WorkingDirectory=/home/ubuntu/apps
   EnvironmentFile=/etc/myapp.env
   ExecStart=/usr/bin/java -jar /home/ubuntu/apps/app.jar
   SuccessExitStatus=143
   Restart=always
   RestartSec=5

   [Install]
   WantedBy=multi-user.target
   ```

5. Enable it:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable myapp
   ```

### Logs

```bash
sudo journalctl -u myapp -f
tail -f /var/log/springboot-api/app.log
```

## Known limitations

- There is no authentication.
- A missing todo or an invalid status filter returns `500` rather than `404` or `400`.
- Request and response bodies, and the `Authorization` header, are written to the logs.
