```
# If you already have a cluster deployed, make sure it has
# at least 2 workers before running e2e

juju deploy canonical-kubernetes
juju config kubernetes-master allow-privileged=true
juju config kubernetes-worker allow-privileged=true
juju deploy cs:~containers/kubernetes-e2e --channel edge
juju config kubernetes-e2e channel=1.7/edge
juju relate kubernetes-e2e easyrsa
juju relate kubernetes-e2e kubernetes-master
juju run-action kubernetes-e2e/0 test
```