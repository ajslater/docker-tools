# docker tools

## docker-container-prune-dangling

Remove stopped containers with dangling (untagged) ancestor images.

Ideally this would be a built-in. Something like:

```sh
docker container prune --filter=ancestor=dangling
```

## docker-system-cleanup

Cleanup dangling docker containers, images, volumes, and networks

I use this in place of `docker system prune` because I don't want to remove all stopped containers. I want to remove
stopped containers that have dangling ancestors

## docker-image-children

Helps figure out docker image parent child relationships.

## docker-scp

Transfer a docker image from one host to another via ssh. Uses `pv` for a progress bar.

## docker-image-remove-untagged

Force remove all untagged images

## install

Copy or symlink the scripts to /usr/local/bin/, using sudo (which asks for your password) when that directory is missing
or not writable by you. The scripts call each other by name, so they only work from a directory on your `PATH`. On
macOS this includes `darwin/docker-shutdown` and `darwin/docker-restart`, which quit and restart Docker Desktop. Also
installs `jq`, `pv` and `ripgrep` with homebrew, which `docker-scp` and `docker-image-remove-untagged` need.
Optionally installs symlinks to this cloned directory with -l parameter

```sh
$ ./install -l
$ docker-cleanup
```
