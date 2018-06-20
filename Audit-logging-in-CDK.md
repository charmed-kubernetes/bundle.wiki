> NOTE: This documentation covers a feature that has not been merged or released to any channel as of 2018-06-20. WIP.
> You can follow the pull request here: https://github.com/kubernetes/kubernetes/pull/64721

## Introduction

This document covers the configuration and usage of audit logging in the Canonical Distribution of Kubernetes.

By default, CDK enables audit logging to files on the kubernetes-master units, located at `/root/cdk/audit/audit.log`, which you can view with `juju ssh`:

```
juju ssh kubernetes-master/0 sudo cat /root/cdk/audit/audit.log
```

## Audit policy configuration

Audit policy defines rules about what events should be recorded and what data they should include. It is configurable on the kubernetes-master charm via the `audit-policy` config.

To view the current policy:
```
juju config kubernetes-master audit-policy
```

To set a new audit policy, it is easiest to write the policy to a file. Assuming you have a file named `audit-policy.yaml` with the following contents:
```
# Log all requests at the Metadata level.
apiVersion: audit.k8s.io/v1beta1
kind: Policy
rules:
- level: Metadata
```

You can set the new audit policy like so:
```
juju config kubernetes-master audit-policy="$(cat audit-policy.yaml)"
```

For more information about audit policy definitions, please refer to the upstream [Kubernetes Audit Policy documentation](https://kubernetes.io/docs/tasks/debug-application-cluster/audit/#audit-policy).

## Audit log backend configuration

The audit log backend writes audit events to a file in JSON format. It is configurable in CDK entirely through the use of the `api-extra-args` config on kubernetes-master.

By default, the log backend is enabled in CDK with the following configuration:

| kube-apiserver config | value |
| --------------------- | ----- |
| audit-log-path        | /root/cdk/audit/audit.log |
| audit-log-maxsize     | 100 |
| audit-log-maxbackup   | 9 |

You can override the defaults by using `api-extra-args`. For example:
```
juju config kubernetes-master api-extra-args="audit-log-path=/root/cdk/my-audit-location audit-log-maxage=30 audit-log-maxsize=200 audit-log-maxbackup=5"
```

Note: `audit-log-path` must be a directory that is writable by the kube-apiserver snap. Any non-hidden folders in `/root`, `/var/snap/kube-apiserver/current`, or `/var/snap/kube-apiserver/common` should work.

Please refer to the upstream [Kubernetes Audit Log Backend documentation](https://kubernetes.io/docs/tasks/debug-application-cluster/audit/#log-backend) for more information about the available options.

## Audit webhook backend configuration

The audit webhook backend sends audit events to a remote API, which is assumed to be the same API as kube-apiserver exposes. This backend is disabled by default in CDK, and is configurable on the kubernetes-master charm via the `audit-webhook-config` option.

To view the current audit webhook configuration:
```
juju config kubernetes-master audit-webhook-config
```

To set a new audit webhook config, it is easiest to write the config to a file. Assuming you have a file named `audit-webhook-config.yaml` with the following contents:
```
apiVersion: v1
kind: Config
preferences: {}
clusters:
- name: example-cluster
  cluster:
    server: http://10.1.35.4
users:
- name: example-user
  user:
    username: some-user
    password: some-password
contexts:
- name: example-context
  context:
    cluster: example-cluster
    user: example-user
current-context: example-context
```

You can set the new audit webhook config with:
```
juju config kubernetes-master audit-webhook-config=”$(cat audit-webhook-config.yaml)”
```

Additional options for the webhook backend can be set by using `api-extra-args`. For example:
```
juju config kubernetes-master api-extra-args="audit-webhook-initial-backoff=20s"
```

Please refer to the upstream [Kubernetes Audit Webhook Backend documentation](https://kubernetes.io/docs/tasks/debug-application-cluster/audit/#webhook-backend) for more information about the audit webhook config format and related options.