# Introduction

> NOTE: Multus support is experimental and work is in progress. Expect this document to change over time.

This document covers the current state of [Multus CNI](https://github.com/intel/multus-cni) support in CDK, with instructions on how to deploy and use it.

Multus support is currently in the POC stage. In the current POC, Multus is provided as a config option in the kubernetes-master charm: `enable-multus-cni=true`. This deploys a DaemonSet into Kubernetes that installs Multus on the kubernetes-worker units and configures them to use it.

# Limitations

1. A CNI subordinate charm (flannel, calico, canal, tigera-secure-ee) is still required to act as the default network for Kubernetes-internal traffic.
   - NOTE: Multus has only been tested with flannel.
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