# release-1.6.2-20170504

## Prerelease

1. Determine release date - **May 4, 2017**

2. Prepare doc PRs upstream - **Not needed for this release**

3. Generate changelog and credits - **See release notes, #4 below**

4. Generate release notes

    1. Draft here: [https://docs.google.com/document/d/1Wm7xXTLQH3-D2aKkocFM25r4tbo1DFPLNCb1ULnauTw/edit#](https://docs.google.com/document/d/1Wm7xXTLQH3-D2aKkocFM25r4tbo1DFPLNCb1ULnauTw/edit#)

    2. No EOL’d versions this release

    3. Sent draft of release notes w/ heads-up to Marco Ceppi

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

