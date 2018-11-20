# NOTE: Remove below once this doc is no longer WIP
This works with th edge versions of `cs:~containers/kubernetes-master` and `cs:~containers/flannel`.
Adjust your cdk bundle appropriately. This will go away once the charms are released to stable.
This wiki was verified with the following bundle:
```yaml
description: A highly-available, production-grade Kubernetes cluster.
series: xenial
services:
  easyrsa:
    annotations:
      gui-x: '450'
      gui-y: '550'
    charm: cs:~containers/easyrsa-117
    constraints: root-disk=8G
    num_units: 1
  etcd:
    annotations:
      gui-x: '800'
      gui-y: '550'
    charm: cs:~containers/etcd-209
    constraints: root-disk=8G
    num_units: 1
    options:
      channel: 3.2/stable
  flannel:
    annotations:
      gui-x: '450'
      gui-y: '750'
    charm: cs:~containers/flannel-229
  kubeapi-load-balancer:
    annotations:
      gui-x: '450'
      gui-y: '250'
    charm: cs:~containers/kubeapi-load-balancer-162
    constraints: root-disk=8G
    expose: true
    num_units: 1
  kubernetes-master:
    annotations:
      gui-x: '800'
      gui-y: '850'
    charm: cs:~containers/kubernetes-master-338
    constraints: cores=2 mem=4G root-disk=16G
    num_units: 1
    options:
      channel: 1.12/stable
  kubernetes-worker:
    annotations:
      gui-x: '100'
      gui-y: '850'
    charm: cs:~containers/kubernetes-worker-239
    constraints: cores=4 mem=4G root-disk=16G
    expose: true
    num_units: 1
    options:
      channel: 1.12/stable
relations:
- - kubernetes-master:kube-api-endpoint
  - kubeapi-load-balancer:apiserver
- - kubernetes-master:loadbalancer
  - kubeapi-load-balancer:loadbalancer
- - kubernetes-master:kube-control
  - kubernetes-worker:kube-control
- - kubernetes-master:certificates
  - easyrsa:client
- - etcd:certificates
  - easyrsa:client
- - kubernetes-master:etcd
  - etcd:db
- - kubernetes-worker:certificates
  - easyrsa:client
- - kubernetes-worker:kube-api-endpoint
  - kubeapi-load-balancer:website
- - kubeapi-load-balancer:certificates
  - easyrsa:client
- - flannel:etcd
  - etcd:db
- - flannel:cni
  - kubernetes-master:cni
- - flannel:cni
  - kubernetes-worker:cni
```
# NOTE: Remove above once this doc is no longer WIP

# Basic Authentication
By default, CDK will use basic authentication for client communications. This is just simple username and password authentication.
# Keystone
Keystone can be used for authentication and authorization if desired. This involves a few steps.

## Quickstart
### Keystone setup
Note that Keystone v3 is required by the webhook. It will NOT work with v2 of the Keystone auth.
If you just want to kick the tires, it's simple to get keystone setup with juju.
Steps:
1) install keystone, mysql, and the dashboard.
2) create domain for Kubernetes
3) create role for Kubernetes admins/users/viewers
4) create Kubernetes project
5) create Kubernetes users

#### Install Keystone
Note that these instructions assume you are installing Queens, which comes by default in Ubuntu Bionic. If your login dashboard looks different than what is displayed, check the distribution of your install.

To deploy with Juju, you can use the following bundle(taken from [openstack base bundle](https://jujucharms.com/openstack-base):

```yaml
series: bionic
applications:
  keystone:
    charm: cs:keystone-283
    num_units: 1
    options:
      openstack-origin: cloud:bionic-rocky
      worker-multiplier: 0.25
      preferred-api-version: 3
  mysql:
    charm: cs:percona-cluster-269
    num_units: 1
    options:
      innodb-buffer-pool-size: 256M
      max-connections: 1000
  openstack-dashboard:
    charm: cs:openstack-dashboard-266
    num_units: 1
    expose: true
    options:
      openstack-origin: cloud:bionic-rocky
relations:
- - keystone:shared-db
  - mysql:shared-db
- - openstack-dashboard:identity-service
  - keystone:identity-service
- - openstack-dashboard:shared-db
  - mysql:shared-db
- - keystone:identity-credentials
  - kubernetes-master:keystone-credentials
```

Save this as `keystone.yaml` and deploy with:

```bash
juju deploy ./keystone.yaml
```

Note that Keystone will need to be reachable from the machine you're running kubectl on in order for the keystone auth to work. The client binary reaches out to the Keystone server directly to authenticate and get an authorization token, which is presented to the Kubernetes API server. On a public cloud provider, this is as easy as `juju expose keystone` and `juju expose openstack-dashboard`, but please consider the security implications of exposing your production servers.

#### Create the domain for Kubernetes
[[https://github.com/juju-solutions/bundle-canonical-kubernetes/blob/mwilson/adding-keystone-images/docs/images/add_domain.png]]
After creating, be sure to set the domain context so users and roles are added to the proper domain
[[https://github.com/juju-solutions/bundle-canonical-kubernetes/blob/mwilson/adding-keystone-images/docs/images/set_domain_context.png]]

#### Create a role for Kubernetes
[[https://github.com/juju-solutions/bundle-canonical-kubernetes/blob/mwilson/adding-keystone-images/docs/images/create_role.png]]
Repeat the process for `k8s-viewers` and `k8s-users` if desired. These values match with the `keystone-policy` configuration option on the kubernetes-master charm.

#### Create project for Kubernetes
[[https://github.com/juju-solutions/bundle-canonical-kubernetes/blob/mwilson/adding-keystone-images/docs/images/create_project.png]]
As with the roles, the project name must match the value in the `keystone-policy` configuration option on the kubernetes-master charm.

#### Create a user for Kubernetes
[[https://github.com/juju-solutions/bundle-canonical-kubernetes/blob/mwilson/adding-keystone-images/docs/images/create_user.png]]
Ensure the user is added to the project created above.

### Kubernetes setup
1. `juju deploy canonical-kubernetes`
2. `juju relate kubernetes-master keystone`
3. Grab a coffee if you deployed Kubernetes. If just relating, it will only take a few minutes to settle. This can be monitored with `watch --color juju status --color`.
4. `juju scp kubernetes-master/0:config ~/.kube/config`
5. `juju scp kubernetes-master/0:kube-keystone.sh ~/kube-keystone.sh`
6. Edit ~/kube-keystone.sh to suit the user.
7. `source ~/kube-keystone.sh`
8. `sudo snap install kubectl` (1.11 or greater is needed)
8. `sudo snap install client-keystone-auth`

Keystone should now be working for Kubernetes.

## Notes
The kubectl config created by the kubernetes-master charm will have the address it uses to connect to Keystone. If the machine that is used with kubectl is unable to reach that address, the file ~/.kube/config will require editing to alter the public address of the Keystone server.

The client binary client-keystone-auth is currently only available as a snap. Another option is to build from the source located in the [cloud-provider-openstack](https://github.com/kubernetes/cloud-provider-openstack/releases) github repository.

## Details
External webhook auth on Kubernetes involves the api server contacting a REST endpoint. In Keystone's case, this is a pod running in the Kubernetes cluster. That pod then contacts the Keystone server to authenticate the user and returns information back to the api server.

### Authentication vs Authorization
There is a distinction between authentication and authorization and it is worth some discussion. Authentication is all about who a user is. Authorization deals with what a user is allowed to do on the cluster. Keystone can handle authentication only or both authentication and authorization.

By default, CDK will setup only authentication with Keystone. This allows the use of other methods such as RBAC for authorization but using Keystone for authentication. In other words, usernames will come from Keystone, but what they can do in the cluster is controlled by another system. This can be changed to also use Keystone for authorization in the configuration for kubernetes-master with the command `juju config kubernetes-master enable-keystone-authorization=true`. When authorization is enabled, the policy is defined in the config. The easiest thing to do is to create a file with the policy desired and then run `juju config kubernetes-master keystone-policy=$(cat policy.yaml)` The default policy is:
```
apiVersion: v1
kind: ConfigMap
metadata:
  name: k8s-auth-policy
  namespace: kube-system
  labels:
    k8s-app: k8s-keystone-auth
data:
  policies: |
    [
      {
       "resource": {
          "verbs": ["get", "list", "watch"],
          "resources": ["*"],
          "version": "*",
          "namespace": "*"
        },
        "match": [
          {
            "type": "role",
            "values": ["k8s-viewers"]
          },
          {
            "type": "project",
            "values": ["k8s"]
          }
        ]
      },
      {
       "resource": {
          "verbs": ["*"],
          "resources": ["*"],
          "version": "*",
          "namespace": "default"
        },
        "match": [
          {
            "type": "role",
            "values": ["k8s-users"]
          },
          {
            "type": "project",
            "values": ["k8s"]
          }
        ]
      },
      {
       "resource": {
          "verbs": ["*"],
          "resources": ["*"],
          "version": "*",
          "namespace": "*"
        },
        "match": [
          {
            "type": "role",
            "values": ["k8s-admins"]
          },
          {
            "type": "project",
            "values": ["k8s"]
          }
        ]
      }
    ]
```
The format is very similar to RBAC and is a mapping of Keystone users and groups to permissions on the cluster.

## Dashboard access with Keystone users.
Since the Kubernetes API server can only validate tokens, the dashboard login requires a token. A token can be retrieved with the function embedded in the kube-keystone.sh script. After sourcing the script from the  instructions above, simply type `get_keystone_token` on the command prompt and a login token will be printed.
Login would then be done via the token option:

[[https://github.com/juju-solutions/bundle-canonical-kubernetes/blob/mwilson/adding-keystone-images/docs/images/kubernetes_dash.png]]
# LDAP via Keystone
Keystone has the ability to use LDAP for authentication. The keystone charm is related to the keystone charm in order to support LDAP. You can read about that on the [keystone-ldap charm page](https://jujucharms.com/keystone-ldap)