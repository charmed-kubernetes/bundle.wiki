# IMPORTANT: If you already have a cluster deployed, make sure it has at least 2 workers before running e2e
```
juju deploy canonical-kubernetes
juju config kubernetes-master allow-privileged=true
juju config kubernetes-worker allow-privileged=true
juju deploy cs:~containers/kubernetes-e2e --channel edge
juju config kubernetes-e2e channel=1.10/edge # or whatever version you want
juju relate kubernetes-e2e easyrsa
juju relate kubernetes-e2e:kubernetes-master kubernetes-master:kube-api-endpoint
juju relate kubernetes-e2e:kube-control kubernetes-master:kube-control
juju run-action kubernetes-e2e/0 test
```