# Introduction

The [docker-registry][charm] charm provides storage and distribution of docker
images. See https://docs.docker.com/registry/ for details.

[charm]: http://jujucharms.com/u/containers/docker-registry

## Deploy

The registry is deployed as a stand alone application and supports integration
with clients that implement the [docker-registry][interface] interface. Many
deployment scenarios are described in the charm readme. For this guide, we'll
set up a registry with TLS and basic (htpasswd) authentication enabled.

[interface]: https://github.com/juju-solutions/interface-docker-registry

Deploy CDK (if needed), and setup the registry:

```bash
juju deploy canonical-kubernetes
juju deploy ~containers/docker-registry --channel beta
juju deploy ~containers/easyrsa

juju relate docker-registry easyrsa
juju config docker-registry \
  auth-basic-user='admin' \
  auth-basic-password='redrum'
```

## Verify

Make note of the registry address. By default, it is only accessible within
the deployment model. See the charm readme for host and proxy configuration
options if needed.

```bash
export IP=`juju run --unit docker-registry/0 'network-get website --ingress-address'`
export PORT=`juju config docker-registry registry-port`
export REGISTRY=$IP:$PORT
```

Now verify basic auth is working:

```bash
juju run --unit docker-registry/0 "docker login -u admin -p redrum $REGISTRY"
Login Succeeded
...
```

## Docker on Kubernetes Workers

Docker on the k8s workers needs to talk to the registry securely, so ensure
proper certificates are in place:

```bash
juju run --application kubernetes-worker "mkdir -p /etc/docker/certs.d/$REGISTRY"
juju run --application kubernetes-worker \
  "ln -s /root/cdk/client.crt /etc/docker/certs.d/$REGISTRY/client.cert"
juju run --application kubernetes-worker \
  "ln -s /root/cdk/client.key /etc/docker/certs.d/$REGISTRY/client.key"
```

Now verify basic auth is working *from a k8s-worker*:

```bash
juju run --unit kubernetes-worker/0 "docker login -u admin -p redrum $REGISTRY"
Login Succeeded
...
```

Next, configure the k8s-workers with login credentials so they can
authenticate non-interactively:

```bash
juju config kubernetes-worker \
  docker-logins="[{\"server\": \"$REGISTRY\", \"username\": \"admin\", \"password\": \"redrum\"}]"
```

## Kubernetes Images

Make a note of the images you want to host in the registry. Minimally,
Kubernetes 1.1x uses the following:

- k8s.gcr.io/pause-amd64:3.1
- quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.16.1
- k8s.gcr.io/defaultbackend-amd64:1.5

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

For this guide, we are only hosting one image in our registry, but the
following steps can be adjusted for any number of images you may need.

To make an image available in the deployed registry, it must be tagged and
pushed. Here's an example of pushing the default backend image to our
registry:

```bash
juju run-action docker-registry/0 \
  push \
  image=k8s.gcr.io/defaultbackend-amd64:1.5 \
  tag=$REGISTRY/defaultbackend-amd64:1.5 \
  --wait
...
  results:
    outcome: success
    raw: pushed 172.31.28.74:5000/k8s.gcr.io/defaultbackend-amd64:1.5
  status: completed
...
```

## Using Hosted Images

The last thing to do is tell k8s to use our registry's image:

```bash
juju config kubernetes-worker \
  default-backend-image=$REGISTRY/defaultbackend-amd64:1.5
```

Repeat for other config-managed images (e.g. `nginx-image`) that you have
pushed to your registry.

>Note: unlike individual configurable images on k8s-workers, images used
by `cdk-addons` are controlled by a k8s-master config option. Push the
addon images (`kubernetes-dashboard`, `heapster`, etc) and tell k8s-master
to use the registry when pulling addons:
`juju config kubernetes-master addons-registry=$REGISTRY`

