```
juju upgrade-charm etcd --channel=edge
juju upgrade-charm kubernetes-master --channel=edge
juju config kubernetes-master channel=1.9/edge
juju run-action kubernetes-master/0 upgrade
juju run-action kubernetes-master/... upgrade
juju upgrade-charm kubernetes-worker --channel=edge
juju config kubernetes-worker channel=1.9/edge
juju run-action kubernetes-worker/0 upgrade
juju run-action kubernetes-worker/1 upgrade
juju run-action kubernetes-worker/... upgrade
juju upgrade-charm flannel --channel=edge
juju upgrade-charm easyrsa --channel=edge
```
If you're running a kubeapi-load-balancer:

```
juju upgrade-charm kubeapi-load-balancer --channel=edge
```