# iximiuz Labs Journal 🐳

Hands-on write-ups from [iximiuz Labs](https://labs.iximiuz.com) challenges,
covering Docker internals, container runtimes, Linux namespaces, cgroups,
Kubernetes and container security.

Each section covers the problem, the key commands, the lesson, and a
**🔒 Security note**: what the topic means for attackers and defenders.

Written while studying for an MSc in Cybersecurity at NTU Singapore.

## Docker

| # | Topic | Challenges | Key lesson |
|---|---|---|---|
| 00 | [Installing Docker Engine](docker/00-install-docker-engine.md) | 3 | Docker Engine = dockerd + containerd + runc |
| 01 | [Running containers](docker/01-running-containers.md) | 7 | `-i`, `-t`, `-d`, CMD and ENTRYPOINT each control a different thing |
| 02 | [Managing containers](docker/02-managing-containers.md) | 8 | A container has a lifecycle: created → running → paused → exited |
| 03 | [Beyond Docker: other runtimes](docker/03-container-runtimes.md) | 4 | Docker is one front-end; containerd and runc do the real work |
| 04 | [Container from scratch with runc](docker/04-runc-container-from-scratch.md) | 1 | A variable used before it is set silently becomes empty |
| 05 | [Namespaces and cgroups](docker/05-namespaces-and-cgroups.md) | 4 | A container is just a Linux process with fences (namespaces) and limits (cgroups) |

## Kubernetes

_Coming soon_

## Networking

_Coming soon_
