# Introduction

The `docker-registry` charm provides storage and distribution of docker
images. See https://docs.docker.com/registry/ for details.

## Deployment

The registry is deployed as a stand alone service and supports integration
with clients that implement the [docker-registry][] interface.

[docker-registry]: https://github.com/juju-solutions/interface-docker-registry

### Standalone Registry

```bash
juju deploy ~containers/docker-registry
```

### Integration with Kubernetes

```bash
juju deploy ~containers/docker-registry
juju deploy canonical-kubernetes
juju relate docker-registry kubernetes-master
juju relate docker-registry kubernetes-worker
```

### Enabling TLS

The `docker-registry` charm supports TLS via the `tls-certificates` relation.
This can be enabled by deploying and relating to TLS provider, such as
easyrsa:

```bash
juju deploy easyrsa
juju relate easyrsa docker-registry
```

### Deploying to a network space

## Hosting Images

To make an image available in your private docker registry, you must tag and
push it. The `docker-registry` charm provides an action that will do this:

```bash
juju run-action --wait docker-registry push \
  image=<image> pull=<True|False> tag=<optional-tag-name>
```

By default, this action will tag/push a local image so it is available from
your registry. If you specify `pull=True`, the action will first pull the
given `image` and subsequently tag/push it.

The default image tag is 'https://[private-ip|http-host]/name:version'. This
can be overriden by specifying the `tag` action paramenter.

## Using basic auth

## Automate image setup with charm relations

## Additional registry actions
