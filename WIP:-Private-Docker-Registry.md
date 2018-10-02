The docker-registry provides storage and distribution of docker images.
See https://docs.docker.com/registry/ for details.

# Deploying
```
juju deploy canonical-kubernetes
juju deploy docker-registry
juju relate docker-registry kubernetes-worker
```

# Hosting Images
To make an image available in your private docker registry, you must tag and
push it. The `docker-registry` charm provides an action that will do this:

```
juju run-action --wait docker-registry host <image>
```