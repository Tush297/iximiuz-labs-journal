# Beyond Docker: Running Containers Across Runtimes

**Skill path:** Beyond Docker | **Challenges:** 4 (+ runc, see [04](04-runc-container-from-scratch.md)) | **Date:** Dec 2026

## Start and inspect containers with Docker

- **Problem:** Baseline: run and inspect a container the familiar way.
- **Key commands:** `docker run -d --name web nginx`, `docker inspect web`
- **Lesson:** Docker is the friendliest layer, but it sits on top of everything else below.

## Start and inspect containers with Podman

- **Problem:** Do the same thing with Podman.
- **Key commands:** `podman run -d --name web nginx`, `podman ps`, `podman inspect web`
- **Lesson:** Podman uses almost the same commands as Docker but has **no background daemon** and runs **rootless** by default. Familiar from RHEL, where Podman is the default.

## Start and inspect containers with nerdctl

- **Problem:** Talk to containerd directly with a Docker-like CLI.
- **Key commands:** `nerdctl run -d --name web nginx`, `nerdctl ps`
- **Lesson:** containerd keeps containers in **namespaces** (not the Linux kind). Docker's containers live in containerd's `moby` namespace, so `nerdctl ps` doesn't show them unless you add `--namespace moby`.

## Start and inspect containers with ctr

- **Problem:** Use containerd's low-level debugging client.
- **Key commands:**
  ```bash
  ctr image pull docker.io/library/nginx:alpine   # full image name required
  ctr run -d docker.io/library/nginx:alpine web
  ctr task ls
  ```
- **Lesson:** `ctr` is raw and unfriendly: full image names, no port publishing, no automatic networking. That shows how much work Docker does for you.

## Big-picture lesson

```
docker CLI → dockerd → containerd → containerd-shim → runc → your process
podman CLI ─────────────────────────────────────────→ runc/crun → your process
nerdctl / ctr ──────→ containerd → containerd-shim → runc → your process
```

Kubernetes skips Docker completely and talks to containerd (or CRI-O) directly.

## 🔒 Security notes

- Security tools that only watch Docker can **miss containers started with ctr or nerdctl** on the same host. An attacker who knows this can hide a container from `docker ps`. Defenders should check at the containerd level too: `ctr --namespace <ns> containers ls` for every namespace.
- Rootless runtimes like Podman limit the damage of a container escape. Breaking out lands the attacker as a normal user, not root.
