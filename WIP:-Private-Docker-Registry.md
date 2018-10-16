# Introduction

The [docker-registry][charm] charm provides storage and distribution of docker
images. See https://docs.docker.com/registry/ for details.

[charm]: http://jujucharms.com/u/containers/docker-registry

## Deployment

The registry is deployed as a stand alone application and supports integration
with clients that implement the [docker-registry][interface] interface.

[interface]: https://github.com/juju-solutions/interface-docker-registry

### Standalone Registry

For testing purposes, a simple, insecure registry can be deployed with:

```bash
juju deploy ~containers/docker-registry
```

### Secure Registry with TLS

The registry charm supports TLS via the `tls-certificates` relation. This can
be enabled by deploying and relating to a TLS provider, such as `easyrsa`:

```bash
juju deploy ~containers/docker-registry
juju deploy easyrsa

juju relate easyrsa docker-registry
```

### Secure Proxied Registry

The registry charm supports an `http` proxy relation that allows operators to
control how the registry is exposed on the network. This is achieved by
relating to a proxy provider, such as `haproxy`:

```bash
juju deploy ~containers/docker-registry
juju deploy easyrsa
juju deploy haproxy

juju relate easyrsa docker-registry
juju relate haproxy docker-registry
juju expose haproxy
```

### Integration with Kubernetes

```bash
juju deploy ~containers/docker-registry
juju deploy canonical-kubernetes

juju relate docker-registry kubernetes-master
juju relate docker-registry kubernetes-worker
```

#### Images used in Kubernetes

Minimally, Kubernetes uses the following docker images:

- k8s.gcr.io/pause-amd64:3.1
- quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.16.1
- sudo docker pull k8s.gcr.io/defaultbackend:1.4

CDK supports optional addons for things like the Kubernetes dashboard,
Heapster, kube-dns, etc. Enabling these addons uses the following additional
images:

- cdkbot/addon-resizer-amd64:1.8.1
- k8s.gcr.io/heapster-amd64:v1.5.3
- k8s.gcr.io/heapster-influxdb-amd64:v1.3.3
- k8s.gcr.io/heapster-grafana-amd64:v4.4.3
- k8s.gcr.io/k8s-dns-kube-dns-amd64:1.14.10
- k8s.gcr.io/k8s-dns-dnsmasq-nanny-amd64:1.14.10
- k8s.gcr.io/k8s-dns-sidecar-amd64:1.14.10
- k8s.gcr.io/kubernetes-dashboard-amd64:v1.8.3
- k8s.gcr.io/metrics-server-amd64:v0.2.1

For Calico/Canal support, the following images are used:

- quay.io/calico/node:v2.6.10
- quay.io/calico/kube-controllers:v1.0.4

And finally, Sonatype Nexus and Rancher use:

- sonatype/nexus3:latest
- rancher/rancher:latest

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

## Configuration

### Using Basic Authentication

Basic auth support can be enabled by setting charm configuration options:

```bash
juju config docker-registry \
  auth-token-issuer=<name> \
  auth-token-realm=<location> \
  auth-token-root-certs=<cert-bundle> \
  auth-token-service=<server>
```

### Swift Storage

The charm supports Swift configuration options that can be used to store
images in a Swift backend:

```bash
juju config docker-registry \
  storage-swift-authurl=<url> \
  storage-swift-container=<container> \
  storage-swift-password=<pass> \
  storage-swift-region=<region> \
  storage-swift-tenant=<tenant> \
  storage-swift-username=<user>
```
