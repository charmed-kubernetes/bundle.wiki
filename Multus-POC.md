# Introduction

> NOTE: Multus support is experimental and work is in progress. Expect this document to change over time.

This document covers the current state of [Multus CNI](https://github.com/intel/multus-cni) support in CDK, with instructions on how to deploy and use it.

Multus support is currently in the POC stage. Multus is provided as a config option in the kubernetes-master charm: `enable-multus-cni=true`. This deploys a DaemonSet into Kubernetes that installs Multus on the kubernetes-worker units and configures them to use it.

# Changelog

```
[2019-05-28] Document started with initial POC.
[2019-05-28] Added example: macvlan with dhcp.
[2019-05-29] Tested with Calico. Added required Calico charm revision to "building your own bundle" section.
[2019-05-30] Added section: Building your own components.
```

# Limitations

1. A CNI subordinate charm (flannel, calico, canal, tigera-secure-ee) is still required to act as the default network for Kubernetes-internal traffic.
   - NOTE: Multus has only been tested with flannel and calico.
2. Only a single CNI subordinate is supported. It's not currently possible to have both Flannel and Calico available in the same deployment.
2. kubernetes-master must be configured with `allow-privileged=true`.
3. Does not work when using a private docker registry.
4. Any desired NetworkAttachmentDefinitions must be created by the user.

Work is ongoing to eliminate as many of these limitations as possible.

# Using the Multus POC

## Quick deployment

A reference bundle is available that deploys CDK with Multus on top of Flannel:

```
juju deploy cs:~cynerva/charmed-kubernetes-multus-0
```

## Building your own bundle

Please take a close look at the reference bundle: https://api.jujucharms.com/v5/~cynerva/bundle/charmed-kubernetes-multus-0/archive/bundle.yaml

At a high level, you need the following:
* kubernetes-master charm: `cs:~cynerva/kubernetes-master-160`
* kubernetes-master cdk-addons resource: `cs:~cynerva/kubernetes-master` resource revision `cdk-addons-22`
   * You can also obtain this from the snap store: `snap download cdk-addons --channel 1.14/edge/multus`
* kubernetes-master configuration: `enable-multus-cni=true allow-privileged=true`
* flannel charm (if using flannel): `cs:~cynerva/flannel-9`
* calico charm (if using calico): `cs:~cynerva/calico-81`

## Building your own components

If you need to build charms or snaps from scratch, and want to include Multus support, make sure you include code from the following PRs:
* https://github.com/charmed-kubernetes/cdk-addons/pull/120
* https://github.com/charmed-kubernetes/charm-kubernetes-master/pull/26
* https://github.com/charmed-kubernetes/charm-flannel/pull/54
* https://github.com/charmed-kubernetes/layer-calico/pull/34

## Example: macvlan with dhcp

This example walks through using the [macvlan](https://github.com/containernetworking/plugins/tree/master/plugins/main/macvlan) and [dhcp](https://github.com/containernetworking/plugins/tree/master/plugins/ipam/dhcp) CNI plugins to attach multiple network interfaces to a single pod. For this example, we'll bridge the pod onto two network interfaces named `ens4` and `ens5`.

The DHCP CNI plugin requires a daemon to be running on each of the Kubernetes nodes. The easiest way to do this is by creating a DaemonSet in Kubernetes:

```
kubectl apply -f - << EOF
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: cni-dhcp
  namespace: kube-system
spec:
  selector:
    matchLabels:
      name: cni-dhcp
  template:
    metadata:
      labels:
        name: cni-dhcp
    spec:
      hostNetwork: true
      hostPID: true
      containers:
      - name: cni-dhcp
        image: docker.io/ubuntu:18.04
        command: ['bash', '-c', 'rm -f /run/cni/dhcp.sock && /opt/cni/bin/dhcp daemon']
        securityContext:
          privileged: true
        volumeMounts:
        - name: cni-bin
          mountPath: /opt/cni/bin
        - name: cni-run
          mountPath: /run/cni
      volumes:
      - name: cni-bin
        hostPath:
          path: /opt/cni/bin
      - name: cni-run
        hostPath:
          path: /run/cni
EOF
```

Create NetworkAttachmentDefinitions for ens4 and ens5:

```
kubectl apply -f - << EOF
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: macvlan-ens4
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "type": "macvlan",
      "master": "ens4",
      "ipam": {
        "type": "dhcp"
      }
    }
---
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: macvlan-ens5
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "type": "macvlan",
      "master": "ens5",
      "ipam": {
        "type": "dhcp"
      }
    }
EOF
```

Create a Pod with the `k8s.v1.cni.cncf.io/networks` annotation:

```
kubectl apply -f - << EOF
apiVersion: v1
kind: Pod
metadata:
  name: ubuntu-macvlan
  namespace: default
  annotations:
    k8s.v1.cni.cncf.io/networks: macvlan-ens4,macvlan-ens5
spec:
  containers:
  - name: ubuntu
    image: docker.io/ubuntu:18.04
    command: ['sleep', '3600']
EOF
```

Verify that the network interfaces exist and have IPs assigned to them:
```
$ kubectl exec -it ubuntu-macvlan -- bash -c "apt update && apt install -y iproute2 && ip addr"
...
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
3: eth0@if19: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UP group default 
    link/ether 0a:75:aa:7d:a0:65 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 10.1.31.10/24 scope global eth0
       valid_lft forever preferred_lft forever
4: net1@if3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    link/ether da:88:d4:0a:4c:07 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 10.88.2.216/24 scope global net1
       valid_lft forever preferred_lft forever
5: net2@if4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    link/ether 42:99:f9:63:f6:08 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet 10.88.3.213/24 scope global net2
       valid_lft forever preferred_lft forever
```

You should expect to see an `eth0` interface that's attached to the implicit default Kubernetes network (Flannel, in this example), plus one `net*` interface for each NetworkAttachmentDefinition referenced in the pod's `k8s.v1.cni.cncf.io/networks` annotation.