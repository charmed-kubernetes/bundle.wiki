Lots of work has gone into the 1.8 release of CDK towards enabling
Kubernetes admin to switch between authorisation modes and enabling
Role-Based Access Control (RBAC). We have introduced a new Juju configuration
parameter with which you can select the authorisation mode used by your
infrastructure. The new config variable is `authorization-mode` and is available
through kubernetes-master by: 

> juju config kubernetes-master authorization-mode=<Your_Desired_mode>

The allowed values map directly to the authorization modules available
in Kubernetes (https://kubernetes.io/docs/admin/authorization/#authorization-modules). 
You have to provide a comma separated list of any of the following
"RBAC", "Node", "Webhook", "ABAC", "AlwaysDeny" and "AlwaysAllow".

By default a new Kubernetes cluster will come up with the "AlwaysAllow" mode.
This ensures maximum compatibility with what you already know about Kubernetes
as this is the mode used by CDK so far.

We recommend you always enable "Node" autorization mode. As described
in https://kubernetes.io/docs/admin/authorization/node/ this special-purpose mode
specifically authorizes API requests made by kubelets. This mode ensures kubelets
have the minimal set of permissions required to operate correctly. Under the hood
CDK will enable 'NodeRestriction' and will issue (and decommision) tokens for
kubernetes-workes as you scale your infrastructure.

In this release spacial care has gone to the RBAC authorization mode
(https://kubernetes.io/docs/admin/authorization/rbac/).
This mode expects respective roles and bindings to be available for
any running services. The approach we have taken for frictionless RBAC is to have the
all roles and bindings already created for you so that the only action
you need to take is to select RBAC as one of the authorization-modes.
When RBAC is not selected the roles continue to exist without having any
effect.

