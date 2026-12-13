# Docker: Installing Docker Engine

**Challenges:** Install Docker Engine on Ubuntu, Debian and Fedora | **Date:** Dec 2026

## Install Docker Engine on Ubuntu / Debian

- **Problem:** Install the official Docker Engine (not the distro's older `docker.io` package).
- **Key commands:**
  ```bash
  sudo apt-get update && sudo apt-get install -y ca-certificates curl
  sudo install -m 0755 -d /etc/apt/keyrings
  sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
  # add Docker's apt repo (swap "ubuntu" for "debian" on Debian), then:
  sudo apt-get update
  sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
  sudo systemctl enable --now docker
  ```
- **Lesson:** Ubuntu and Debian use the same steps; only the repo URL changes.

## Install Docker Engine on Fedora

- **Problem:** Same goal, on an RPM-based distro.
- **Key commands:**
  ```bash
  sudo dnf config-manager addrepo --from-repofile=https://download.docker.com/linux/fedora/docker-ce.repo
  sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
  sudo systemctl enable --now docker
  ```
- **Lesson:** Fedora doesn't start Docker after install. `systemctl enable --now` both starts it and makes it start on boot. (Older dnf versions use `--add-repo` instead of `addrepo`.)

## Big-picture lesson

"Docker" is really several pieces installed together:

| Piece | Job |
|---|---|
| `docker` (CLI) | The command you type |
| `dockerd` | The background service that receives those commands |
| `containerd` | Manages images and containers |
| `runc` | Actually creates the container (namespaces + cgroups) |

## 🔒 Security note

Being in the `docker` group (`usermod -aG docker $USER`) is **equal to having root** on the host. Anyone in it can run `docker run -v /:/host ...` and read or change any file on the machine. On real servers, treat docker group membership like sudo access.
