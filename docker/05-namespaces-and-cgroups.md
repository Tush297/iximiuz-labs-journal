# Explore Linux Namespaces and Control Groups (cgroups)

**Challenges:** 4 | **Date:** Dec 2026

**In one line:** namespaces decide what a container can **see**; cgroups decide how much it can **use**.

## Run multiple containers in shared namespaces

- **Problem:** Make two containers share parts of their isolation, e.g. the same network.
- **Key commands:**
  ```bash
  docker run -d --name app nginx
  docker run -it --network container:app alpine wget -qO- localhost   # same network
  docker run -it --pid container:app alpine ps aux                    # sees app's processes
  ```
- **Lesson:** Sharing a namespace makes two containers act like one machine for that resource. This is exactly how **Kubernetes Pods** work: all containers in a Pod share one network namespace, so they reach each other on `localhost`.

## Execute host commands in container's namespaces

- **Problem:** Use the **host's** tools to look inside a container's namespaces, for when the container image has no tools at all.
- **Key commands:**
  ```bash
  PID=$(docker inspect -f '{{.State.Pid}}' app)
  sudo nsenter -t $PID -n ip addr     # host's `ip` command, container's network
  ```
- **Lesson:** `nsenter` steps into one or more namespaces of a running process. It's the go-to trick for debugging minimal or distroless containers.

## Limit container's CPU and memory (cgroup)

- **Problem:** Stop a container from using too much CPU or memory.
- **Key commands:** `docker run --cpus 0.5 --memory 128m ...`, then look at `cpu.max` and `memory.max` in the container's folder under `/sys/fs/cgroup/`
- **Lesson:** Docker flags are just a nicer way to write numbers into cgroup files. A container that goes over its memory limit gets **OOM-killed** (exit code 137).

## Freeze and thaw Linux processes (cgroup)

- **Problem:** Freeze a group of processes and resume them later.
- **Key commands:** `echo 1 > /sys/fs/cgroup/<group>/cgroup.freeze` (freeze), `echo 0 > ...` (thaw)
- **Lesson:** This is exactly what `docker pause` does under the hood.

## 🔒 Security notes

- **Shared PID namespace = visibility.** With `--pid container:x` or `--pid host`, a container can see (and, with enough privileges, attack) other processes. `--pid host` in a config file is a red flag during a review.
- **`nsenter` is dual-use.** Defenders use it to investigate; an attacker who has escaped to the host uses it to jump into other containers.
- **No limits = easy denial of service.** One container without `--memory` / `--cpus` can starve every other container on the host. Resource limits are a security control, not just a performance setting.
- **Freezing a compromised container** (cgroup freeze / `docker pause`) stops the attacker instantly while keeping memory intact for forensics.
