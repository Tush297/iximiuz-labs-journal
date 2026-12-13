# Create and Run Containers "Manually" with runc

**Category:** Docker internals | **Difficulty:** Hard | **Date:** 2026-12-12

## Problem

Run an nginx container **without Docker**: build an OCI bundle, configure it
by hand, and give it networking by hand.

## What I did

1. `runc spec` to generate a default `config.json`
2. Exported nginx's filesystem into `rootfs/` with `docker export`
3. Edited `config.json` with `jq`:
   - process args → `nginx -g "daemon off;"`
   - terminal off (`.process.terminal = false`)
   - writable root filesystem (`.root.readonly = false`)
   - added capabilities `CAP_CHOWN`, `CAP_SETGID`, `CAP_SETUID`
4. `runc create --bundle $(pwd) container-1`
5. Got the container's PID: `CONTAINER_PID=$(runc state container-1 | jq .pid)`
6. Linked the container's network namespace so `ip netns` could see it:
   `ln -sT /proc/${CONTAINER_PID}/ns/net /run/netns/container-1`
7. Created a veth pair (a virtual cable), moved one end into the container,
   gave both ends IPs (`192.168.0.1` host, `192.168.0.2` container)
8. `runc start container-1`, then `curl http://192.168.0.2` returned the nginx welcome page ✅

## What broke / where I got stuck

I ran the `ln -sT /proc/${CONTAINER_PID}/ns/net ...` step **before** setting
`CONTAINER_PID`. Bash didn't throw an error: the empty variable just turned
the command into `ln -sT /proc//ns/net ...`, which created a broken symlink.

On top of that, the line `CONTAINER_PID=$(...)` prints nothing (assigning a
variable is silent), so I thought getting the PID had failed.

**Fix:** `echo $CONTAINER_PID` to see the value, removed the broken symlink,
recreated it. I needed the solution to spot this.

## Lesson

- **Docker = a friendly wrapper** around runc + namespaces + cgroups. This lab
  is what Docker does every time I type `docker run`.
- After `runc create`, the container isn't running nginx yet. A small
  **`runc init`** process waits inside the new namespaces until `runc start`.
- A container process has **two PIDs**: PID 1 inside its own PID namespace,
  and a normal PID on the host.
- In Bash, always `echo` a variable before relying on it.

## 🔒 Security note

The capabilities step shows the principle of **least privilege** in action.
runc's default config gives the process only a small set of capabilities,
and I added just the three nginx needs. Docker's `--privileged` flag does the
opposite: it hands over almost everything, which is why it's a top
container-escape risk.
