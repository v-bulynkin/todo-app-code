# Todo Application — Code Repository

Source code for the todo application microservices.

## Components

| Component | Description |
|-----------|-------------|
| **todo-app** | Frontend — serves HTML/JS, handles UI for todo items, caches random pictures |
| **todo-backend** | REST API — CRUD operations for todos, PostgreSQL persistence, publishes events to NATS |
| **broadcaster** | Notification service — subscribes to NATS events, forwards to Telegram or HTTP webhook |
| **todo-db-backup** | Backup utility — PostgreSQL backup image for CronJob |

## Architecture

```
[User] <-> [Todo-app] <-> [Todo-backend] <-> [PostgreSQL]
                        |
                        | (publishes events)
                        v
                       [NATS]
                        |
                        | (subscribes via queue group)
                        v
                   [Broadcaster]
                        |
                        | (HTTP POST)
                        v
              [External Service (Telegram/Webhook)]
```

## CI

- **Push to `main`** → builds Docker images (except todo-db-backup), pushes to Docker Hub, updates the **staging** in [config-repo](https://github.com/v-bulynkin/todo-app-config).
- **Push a tag** → Updates the **production** in [config-repo](https://github.com/v-bulynkin/todo-app-config).

## Required secrets & variables (GitHub Actions)

| Type | Name | Description |
|------|------|-------------|
| Secret | `DOCKERHUB_USERNAME` | Docker Hub username |
| Secret | `DOCKERHUB_PASSWORD` | Docker Hub password |
| Secret | `PAT` | Personal access token for working with config-repo |
| Variable | `CONFIG_REPO` | Config repo URL (`v-bulynkin/todo-app-config`) |
