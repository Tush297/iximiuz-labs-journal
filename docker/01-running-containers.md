# Docker 101: Running Containers

**Skill path:** Docker 101 | **Challenges:** 7 | **Date:** Dec 2026

## Run containers from existing images

- **Problem:** Start containers from ready-made images: a server, a CLI tool and a Linux shell.
- **Key commands:** `docker run nginx`, `docker run alpine echo hello`, `docker run -it ubuntu bash`
- **Lesson:** `docker run` = pull the image (if missing) + create the container + start it.

## Run background containers, read logs, and attach

- **Problem:** Run a server in the background and look at what it's doing.
- **Key commands:**
  ```bash
  docker run -d --name web nginx   # -d = detached (background)
  docker logs -f web               # follow the logs
  docker attach web                # connect to its stdout/stdin
  ```
- **Lesson:** Leave an attached container with **Ctrl+P, Ctrl+Q**. Ctrl+C sends a signal to the app and can stop it.

## Run containers overriding default command

- **Problem:** Run an image with a different command than the one it was built with.
- **Key commands:** `docker run nginx nginx -v` (anything after the image name replaces `CMD`)
- **Lesson:** Arguments after the image name replace the image's `CMD`, not its `ENTRYPOINT`.

## Run CLI tools in containers (interactive mode)

- **Problem:** Use a containerised tool that reads input from a pipe.
- **Key commands:** `echo '{"a":1}' | docker run -i --rm <jq-image> .a`
- **Lesson:** `-i` keeps stdin open so the container can read piped input. `--rm` deletes the container when it exits, so no clutter is left behind.

## Run shells in containers (TTY-controlled mode)

- **Problem:** Get a proper interactive shell inside a container.
- **Key commands:** `docker run -it ubuntu bash`
- **Lesson:** `-i` = keep input open, `-t` = give it a terminal. A shell needs **both**: without `-t` there's no prompt and no line editing.

## Run containers with arbitrary entrypoints

- **Problem:** Replace the image's main program entirely.
- **Key commands:** `docker run --entrypoint sh -it nginx`
- **Lesson:** `ENTRYPOINT` is the program and `CMD` is its default arguments. `--entrypoint` replaces the program itself. Useful for debugging an image that crashes on start.

## Pass environment variables to containers

- **Problem:** Configure an app inside a container without rebuilding the image.
- **Key commands:** `docker run -e APP_MODE=prod ...`, `docker run --env-file app.env ...`
- **Lesson:** Environment variables are the standard way to configure containers (12-factor apps).

## 🔒 Security notes

- **Environment variables are not secret.** Anyone who can run `docker inspect <container>` sees every variable in plain text, and they also show up in `/proc/<pid>/environ`. Real secrets belong in a secrets manager (Vault, Docker/Kubernetes secrets), not `-e PASSWORD=...`.
- `--entrypoint sh` is also how attackers and auditors get a shell inside an image to look for hard-coded credentials.
