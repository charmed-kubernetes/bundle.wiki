# Basic Authentication
By default, CDK will use basic authentication for client communications. This is just simple username and password authentication.
# Keystone
Keystone can be used for authentication and authorization if desired. This involves a few steps.

## Quickstart
1. Begin with a working CDK install and Keystone managed by Juju.
2. `juju relate kubernetes-master keystone`
3. Wait for things to settle at this point, which will take a couple minutes and can be monitored with juju status.
4. `juju scp kubernetes-master/0:config ~/.kube/config`
5. `kubectl config use-context keystone`
6. `juju scp kubernetes-master/0:kube-keystone.sh ~/ && sh ~/kube-keystone.sh`
7. Edit ~/kube-keystone.sh to suit the user.
8. `snap install client-keystone-auth`
9. `export OS_USERNAME=myuser && export OS_DOMAIN_NAME=k8s`

Keystone should now be working for Kubernetes. 

## Notes
The kubectl config created by the kubernetes-master charm will have the address it uses to connect to Keystone. If the machine that is used with kubectl is unable to reach that address, the file ~/.kube/config will require editing to alter the public address of the Keystone server.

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
# LDAP via Keystone
Keystone has the ability to use LDAP for authentication. The keystone charm is related to the keystone charm in order to support LDAP. You can read about that on the [keystone-ldap charm page](https://jujucharms.com/keystone-ldap)