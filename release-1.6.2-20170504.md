# release-1.6.2-20170504

## Prerelease

1. Determine release date - May 4, 2017

2. Prepare doc PRs upstream

    1. These are the docs: [http://kubernetes.io/](http://kubernetes.io/docs/)

        1. [https://github.com/kubernetes/kubernetes.github.io](https://github.com/kubernetes/kubernetes.github.io)

        2. Example: [https://github.com/kubernetes/kubernetes.github.io/pull/3207](https://github.com/kubernetes/kubernetes.github.io/pull/3207)

        3. Allow ~4 days lead time to get PR merged before the release?

    2. Only necessary to update these docs when behavior is changing, or new features are being added

3. Generate changelog and credits (manual)

```
Kubernetes 1.6.2 snaps
Update outdated link in kubernetes-master readme - pr:44988
Update kubernetes-e2e charm to use snaps - pr:45044
Add namespace-{list, create, delete} actions to the kubernetes-master layer - pr:44277
Add cifs-utils package to kubernetes-worker (required for Azure) - pr:45117, fixes:juju-solutions/bundle-canonical-kubernetes#227
Document NodePort networking for CDK - pr:44863, fixes:juju-solutions/bundle-canonical-kubernetes#259

Bug fix: Faster juju status updates when charm config changes - pr:44959, fixes:juju-solutions/bundle-canonical-kubernetes#263
Bug fix: Make new leader retrieve certs from old leader - pr:43620, fixes:43563
Bug fix: Append authentication tokens instead of overwriting - pr:43620, fixes:43519
Bug fix: Ensure kubernetes-worker juju layer registry action uses correct ingress controller option name - pr:44921, fixes:44920
Bug fix: Send dns details only after cdk-addons are configured - pr:44945, fixes:40386, fixes: juju-solutions/bundle-canonical-kubernetes#262
Bug fix: Fix ceph-secret type to kubernetes.io/rbd - pr:44635
Bug fix: When multiple masters, make worker choose one at random instead of trying to use all - pr:44677, fixes:juju-solutions/bundle-canonical-kubernetes#255
Bug fix: Prevent installation of upstream (possibly unsupported by k8s) docker - pr:44681
Bug fix: Add --delete-local-data option to pause action - pr:44391, fixes:44392
Bug fix: Handle etcd scale events properly - pr:44967, fixes:43461
Bug fix: Resolve juju vsphere hostname bug showing only a single node in a scaled node-pool - pr:44780, fixes:juju-solutions/bundle-canonical-kubernetes#237
```

4. Generate release notes

    1. Template: [https://docs.google.com/document/d/1amyUwQSrDrSc28FZFFqW0rWnKUcm7nYax6_TXBAyirw/edit#heading=h.5osj4o5od74d](https://docs.google.com/document/d/1amyUwQSrDrSc28FZFFqW0rWnKUcm7nYax6_TXBAyirw/edit#heading=h.5osj4o5od74d)

    2. Include announcement about EOL’d versions

    3. Send release notes w/ heads-up to James Donner & Marco Ceppi

5. Regression Tests

    1. Long term this will be done by CI nightly

    2. Meantime:

        1. Run e2e on azure, aws, gce, lxd, openstack (oil lab - larrymi): [https://github.com/juju-solutions/bundle-canonical-kubernetes/wiki/Running-e2e-Tests](https://github.com/juju-solutions/bundle-canonical-kubernetes/wiki/Running-e2e-Tests)

        2. Run bundle tests

6. Green Grid of Testing Goodness

    1. [https://k8s-testgrid.appspot.com/canonical-kubernetes](https://k8s-testgrid.appspot.com/canonical-kubernetes)

    2. Overview: [https://k8s-gubernator.appspot.com/builds/canonical-kubernetes-tests/logs-gke/kubernetes-gce-e2e-node](https://k8s-gubernator.appspot.com/builds/canonical-kubernetes-tests/logs-gke/kubernetes-gce-e2e-node)

    3. Tests expire after 2 weeks

    4. [http://ci.containers.juju.solutions/job/kubernetes-e2e-gce](http://ci.containers.juju.solutions/job/kubernetes-e2e-gce)

    5. [https://github.com/juju-solutions/kubernetes-jenkins/blob/master/jenkins-e2e.sh](https://github.com/juju-solutions/kubernetes-jenkins/blob/master/jenkins-e2e.sh)

## Release

1. Tag

    1. Pull upstream into juju-solutions/kubernetes

    2. `git co master && git tag 1.6.1-20170501 && git push juju-solutions master --tags`

2. Run kubernetes-release**-charms** CI job, passing the git tag for our release, edge channel

    1. For ‘other’ charms, use master for now

3. Run kubernetes-release**-bundles** CI job, passing the git tag for our release, edge channel

4. Run mv_bundle for edge -> stable

## Post-release

1. Post changelog/announcement on insights.ubuntu.com

    1. James Donner & Marco Ceppi - they post to i.u.c

    2. Ping James Donner for social media announcements

2. Announce on appropriate upstream mailing list

    1. [kubernetes-users@googlegroups.com](mailto:kubernetes-users@googlegroups.com)

    2. Must be subscribed to mail

3. Post on /r/kubernetes and HN (Marco?)

