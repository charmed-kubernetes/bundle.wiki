```
juju upgrade-charm etcd --channel=edge
juju upgrade-charm kubernetes-master --channel=edge
juju config kubernetes-master channel=1.7/stable
juju upgrade-charm kubernetes-worker --channel=edge
juju config kubernetes-worker channel=1.7/stable
juju run-action kubernetes-worker/0 upgrade
juju run-action kubernetes-worker/1 upgrade
juju run-action kubernetes-worker/... upgrade
juju upgrade-charm flannel --channel=edge
juju upgrade-charm easyrsa --channel=edge
```