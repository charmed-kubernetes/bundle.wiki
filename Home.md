# Supported Versions
See [Supported Kubernetes Versions](https://github.com/juju-solutions/bundle-canonical-kubernetes/wiki/Supported-Kubernetes-Versions).

# Bundle Revisions

Most recent stable bundle for each Kubernetes version can be found in the official Charmed Kubernetes documentation: https://ubuntu.com/kubernetes/docs/install-manual

# Debugging

If your deployment is broken and you'd like help debugging it, please run [juju-crashdump](https://github.com/juju/juju-crashdump) and then post an [issue](https://bugs.launchpad.net/charmed-kubernetes) with the resulting tarball attached. To run juju-crashdump:
```
sudo snap install juju-crashdump --channel edge
juju-crashdump -a debug-layer -a config
```