## What is extra_sans
The extra_sans configuration option is there to allow extra SAN entries in the generated certificate for the load balancer and the Kubernetes api server. This allows the cluster to be accessed via dns name or through some external load balancer.

## Load Balancer
The load balancer will watch for certificate changes and SIGHUP nginx. It does this by using `host.service_restart('nginx')` which ultimately get us to the command `systemctl restart nginx`. This is a graceful restart, which will not disrupt service.

## Kubernetes Master
The master nodes uses a certificate to secure communication to the api server. The master has a config variable called extra_sans which allows the administrator to add SAN entries to the certificate. When this config changes, the master node(s) will regenerate its certificate and restart the api server to update the certificate used for communication. This is disruptive and restarts the api server.

## Usage
Usage is the same for both the Kubernetes master and the load balancer. The configuration option takes a space-separated list of extra entries.
```
juju config kubernetes-master/0 extra_sans="master.mydomain.com lb.mydomain.com"
juju config kubeapi-load-balancer/0 extra_sans="master.mydomain.com lb.mydomain.com"
```
To clear the entries out of the certificate, use an empty string
```
juju config kubernetes-master/0 extra_sans=""
juju config kubeapi-load-balancer/0 extra_sans=""
```