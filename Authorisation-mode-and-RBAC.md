With the 1.8 release of CDK we have instroduced a new configuration
parameter to allow you to specify the authorisation mode used by your
infrastructure. The new config variable is `authorization-mode` and you
can set it on the kubernetes master by: 

> juju config kubernetes-master authorization-mode=<Your_Desired_mode>

This parameter maps directly to the authorization modules available
in Kubernetes (https://kubernetes.io/docs/admin/authorization/#authorization-modules). 
You have to provide a comma separated list of any of the following
values are "RBAC", "Node", "Webhook", "ABAC", "AlwaysDeny" and "AlwaysAllow".

The default mode is "AlwaysAllow". We selected this mode to be the default
one so as to ensure backwards compatibility with preexisting deployments.

When you select the "Node" autorization mode, the 'NodeRestriction'
admission control is enabled automaticaly as described
in https://kubernetes.io/docs/admin/authorization/node/

In this release spacial care has gone to the RBAC authorization mode.
This mode expects respective roles and bindings tou be available for
any running services. The apporach we have taken for RBAC is to have the
all roles and bindings already created for you so that the only action
you need to take is to select RBAC as one of the authorization-modes.
When RBAC is not selected the roles continue to exist without having any
effect.



  
