# Docker 101: Managing Containers

**Skill path:** Docker 101 | **Challenges:** 8 | **Date:** Dec 2026

## Execute commands in running containers

- **Problem:** Run a command inside a container that's already running.
- **Key commands:** `docker exec -it web sh`, `docker exec web cat /etc/nginx/nginx.conf`
- **Lesson:** `exec` starts an **extra** process inside the running container's namespaces. `run` creates a **new** container.

## List containers and check their statuses

- **Problem:** Find containers and see what state they're in.
- **Key commands:**
  ```bash
  docker ps                        # running only
  docker ps -a                     # all, including stopped
  docker ps -a --filter status=exited
  docker inspect -f '{{.State.Status}}' web
  ```
- **Lesson:** Stopped containers don't disappear. They stay until you `docker rm` them.

## Stop and restart containers manually

- **Problem:** Stop and restart a container cleanly.
- **Key commands:** `docker stop web`, `docker start web`, `docker restart web`
- **Lesson:** `docker stop` sends **SIGTERM**, waits 10 seconds, then sends **SIGKILL**. Change the wait with `-t`.

## Restart containers on failure automatically

- **Problem:** Make a crashing container come back on its own.
- **Key commands:** `docker run -d --restart on-failure:3 ...`
- **Lesson:** Restart policies: `no` (default), `on-failure[:max]`, `always`, `unless-stopped`. `on-failure` only restarts when the exit code isn't 0.

## Restart containers on host machine reboot

- **Problem:** Keep a container running after the server reboots.
- **Key commands:** `docker run -d --restart unless-stopped ...` + `systemctl enable docker`
- **Lesson:** It needs **both**: a restart policy on the container **and** the Docker service enabled at boot. `unless-stopped` respects a manual `docker stop`; `always` doesn't.

## Signal containerized applications

- **Problem:** Send a specific signal to an app, e.g. to reload config.
- **Key commands:** `docker kill --signal=SIGHUP web`
- **Lesson:** Despite the name, `docker kill` can send **any** signal, not just kill. A process running as **PID 1** ignores signals it has no handler for, which is why some containers won't stop politely and get killed after the timeout.

## Pause and unpause running containers

- **Problem:** Temporarily freeze a container without stopping it.
- **Key commands:** `docker pause web`, `docker unpause web`
- **Lesson:** Pause uses the **cgroup freezer**. Processes are frozen in memory and get no signal at all, unlike `stop`.

## Create, start, pause, stop, and remove containers

- **Problem:** Walk a container through its whole lifecycle step by step.
- **Key commands:** `docker create` → `docker start` → `docker pause` / `unpause` → `docker stop` → `docker rm`
- **Lesson:** `docker run` is just `create` + `start` combined. States: **created → running → paused → exited → removed**.

## 🔒 Security notes

- `docker exec` is how incident responders get inside a suspicious container. It's also how an attacker with Docker access gets in, so exec activity is worth logging.
- A **paused** container keeps everything in memory. That's useful in forensics: freeze a compromised container, then capture its memory before evidence disappears.
- Restart policies can hide a crash-looping compromised container. Watch for containers with a suspiciously high restart count (`docker inspect -f '{{.RestartCount}}'`).
