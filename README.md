# Celery + Redis + RabbitMQ demo

A tiny Docker Compose stack that shows how **Celery** runs a background job:

1. The **client** sends a “pick a random number” task.
2. **RabbitMQ** holds the task until a worker is free (the message broker).
3. The **Celery worker** runs the task (waits 5 seconds, then picks a number).
4. The result is stored in **Redis** (the result backend).
5. The client polls until the result is ready, then prints it.

```
client.py  --delay-->  RabbitMQ  -->  celery_worker (sleep 5, random int)
                                          |
                                          v
client.py  <--poll--  Redis (stores the answer)
```

---

## What each piece does

| Piece | Role | Simple analogy |
| --- | --- | --- |
| `client.py` | Submits the task and waits for the answer | Customer placing an order |
| `worker.py` | Defines and runs the Celery task | Cook in the kitchen |
| RabbitMQ | Queue that carries the job | Waiter taking the order |
| Redis | Stores the finished result | Tray holding finished food |
| Docker Compose | Starts everything together | Opening the whole restaurant |

### Files

| File | Purpose |
| --- | --- |
| `worker.py` | Celery app + `random_number` task |
| `client.py` | Sends the task with `.delay()` and polls `AsyncResult` |
| `docker-compose.yml` | RabbitMQ, Redis, worker, and client services |
| `Dockerfile` | Python image used by worker and client |
| `rabbitmq.conf` | RabbitMQ settings (permits Celery’s `global_qos` usage) |
| `requirements.txt` | `celery[redis]` |
| `.env` | Secrets / URLs (copy from `.env.example`) |

---

## Quick start

1. Copy the env file and edit if you want:

   ```bash
   cp .env.example .env
   ```

2. Build and start everything:

   ```bash
   docker compose up --build
   ```

3. Watch the logs. You should see roughly:

   - RabbitMQ becoming healthy
   - `celery@... ready.` — worker is waiting for jobs
   - Client: `Submitted task`, then states like `PENDING` / `STARTED`
   - Client prints a number (0–100) when the task finishes

4. Stop with `Ctrl+C`, or detach with `d` and later run `docker compose down`.

### Useful URLs / commands

- RabbitMQ management UI: [http://localhost:15672](http://localhost:15672)  
  (login with `RABBITMQ_USER` / `RABBITMQ_PASS` from `.env`)
- Rebuild after code changes: `docker compose up --build`
- Tear down (keep volumes): `docker compose down`
- Tear down and wipe data: `docker compose down -v`

---

## How the code flows

### Worker (`worker.py`)

- Creates a Celery app named `random_number`.
- `broker` = RabbitMQ URL from `CELERY_BROKER_URL`.
- `backend` = Redis URL from `CELERY_BACKEND_URL`.
- `@app.task` marks `random_number` as a background job.
- The task sleeps 5 seconds (fake work), then returns `random.randint(0, 100)`.

> Note: the client passes `100` as `max_value`, but the task currently ignores that argument and always uses `0..100`.

### Client (`client.py`)

1. Sleeps 5 seconds so Redis / RabbitMQ / the worker can start.
2. `random_number.delay(100)` — **send** the job to the queue (do not run it in the client process).
3. Builds an `AsyncResult` from the task id (a “ticket” to check later).
4. Loops: if `result.ready()`, print `result.get()` and exit; else print `result.state` and sleep 1 second.

That loop is **polling**: keep asking “ready yet?” until Redis has the answer.

---

## Environment variables

Set these in `.env` (see `.env.example`):

| Variable | Used by | Meaning |
| --- | --- | --- |
| `RABBITMQ_USER` | RabbitMQ | Broker login user |
| `RABBITMQ_PASS` | RabbitMQ | Broker login password |
| `CELERY_BROKER_URL` | Worker / client | Where to send tasks (`amqp://...@rabbitmq:5672//`) |
| `CELERY_BACKEND_URL` | Worker / client | Where to store results (`redis://redis:6379/0`) |

Inside Compose, hostnames `rabbitmq` and `redis` are the service names.

---

## RabbitMQ `global_qos` warning

Without `rabbitmq.conf`, you may see logs like:

```text
Feature `global_qos` is deprecated.
...
deprecated_features.permit.global_qos = true
```

**Why:** Celery still uses RabbitMQ’s global QoS (prefetch) API. RabbitMQ warns that this feature will not be allowed by default in a future version.

**What we did:** `rabbitmq.conf` sets:

```ini
deprecated_features.permit.global_qos = true
```

and Compose mounts it into the broker:

```yaml
volumes:
  - ./rabbitmq.conf:/etc/rabbitmq/rabbitmq.conf:ro
```

That keeps Celery working and silences the deprecation noise for this demo. When Celery/Kombu stop using global QoS, this permit can be removed.

---

## Services in Compose

| Service | Image / build | Starts when |
| --- | --- | --- |
| `rabbitmq` | `rabbitmq:3-management` | Immediately; healthcheck via `rabbitmq-diagnostics ping` |
| `redis` | `redis:7-alpine` | Immediately; healthcheck via `redis-cli ping` |
| `celery_worker` | build `.` | After RabbitMQ + Redis are healthy |
| `client` | build `.` | After RabbitMQ + Redis healthy and worker has started |

Named volumes `rabbitmq_data` and `redis_data` keep broker/result data across restarts.
