Deploying Charmed Kubernetes or kubernetes-core with the localhost (lxd) provider requires a special lxd profile. This lxd profile will give elevated privileges to the LXD containers comprising the infrastructure. You can see how the profile looks in the respective [conjure-up spell](https://github.com/conjure-up/spells/blob/master/charmed-kubernetes/steps/00_process-providertype/lxd-profile.yaml).

### NOTE: lxd 3.x is required
### NOTE: "dir" storage is required
Although lxd supports zfs and btrfs storage, the Kubernetes bundles currently only work on dir storage. We intend to fix this, but for now you must use dir storage.

### The profile
```yaml
name: juju-##MODEL##
config:
  boot.autostart: "true"
  linux.kernel_modules: ip_tables,ip6_tables,netlink_diag,nf_nat,overlay
  raw.lxc: |
    lxc.apparmor.profile=unconfined
    lxc.mount.auto=proc:rw sys:rw
    lxc.cap.drop=
  security.nesting: "true"
  security.privileged: "true"
description: ""
devices:
  aadisable:
    path: /sys/module/nf_conntrack/parameters/hashsize
    source: /dev/null
    type: disk
  aadisable1:
    path: /sys/module/apparmor/parameters/enabled
    source: /dev/null
    type: disk
  aadisable2:
    path: /dev/kmsg
    source: /dev/kmsg
    type: unix-char
```

### Privileged containers
Docker containers that require hardware access must be run in `--privileged` mode. Examples of this include using Calico CNI or allowing container access to NVIDIA GPUs. If you need to run privileged docker containers, modify the above profile with the following:
```diff
-    lxc.mount.auto=proc:rw sys:rw
+    lxc.mount.auto=proc:rw sys:rw cgroup:rw
+    lxc.cgroup.devices.allow=a
```

### Apply the profile
In a conjure-up assisted deployment this profile will get applied as part of the installation process.
In a non conjure-up assisted deployment you need to manually apply the profile. To do so you need to replace  `##MODEL##` with the model name you have for Kubernetes and pass the profile to LXD as shown in the respective [conjure-up spell](https://github.com/conjure-up/spells/blob/master/charmed-kubernetes/steps/00_process-providertype/before-deploy) (for example, if your juju model is named "kubernetes", your resulting LXD profile should be named "juju-kubernetes"):

```
sed "s/##MODEL##/$JUJU_MODEL/" "$(scriptPath)/lxd-profile.yaml" | lxc profile edit "juju-$JUJU_MODEL"
```

**Note: If using clustered LXD, you must apply the profile on each host in the LXD cluster.**

### Configure networking proxy
If not using conjure-up, it is required to manually set the proxy mode to userspace:

```
juju config -m "$JUJU_CONTROLLER:$JUJU_MODEL" kubernetes-worker proxy-extra-args="proxy-mode=userspace"
```


### A brief description of the configuration options
    
* **boot.autostart: "true"**: 
Always start the container when LXD starts. This is needed to start the container when the host boots.

* **linux.kernel_modules: ip_tables,ip6_tables,netlink_diag,nf_nat,overlay**:
Comma separated list of kernel modules to load before starting the container

* **raw.lxc**: 
Raw LXC configuration to be appended to the generated one

* **lxc.apparmor.profile=unconfined**:
Disable AppArmor. Allow the container to talk to a bunch of subsystems of the host (eg /sys) (see [1]). By default AppArmor will block nested hosting of containers, however Kubernetes needs to host Docker containers. Docker containers need to be confined based on their profiles thus we rely on confining them and not the hosts. If you can account for the needs of the Docker containers you could tighten the AppArmor profile instead of disabling it completely, as suggested in [1].

* **lxc.cap.drop=**:
Do not drop any capabilities [4]. For justification see above.

* **lxc.mount.auto=proc:rw sys:rw**:
Mount proc and sys rw [5]. For privileged containers, lxc over-mounts part of /proc as read-only to avoid damage to the host. Kubernetes will complain with messages like `Failed to start ContainerManager open /proc/sys/kernel/panic: permission denied`

* **security.nesting: "true"**:
Support running lxd (nested) inside the container. 

* **security.privileged: "true"**:
Runs the container in privileged mode, not using kernel namespaces [6, 7]. This is needed because hosted Docker containers may need to access for example storage devices (See comment in [9]).

* **devices: disable /sys/module/nf_conntrack/parameters/hashsize and /sys/module/apparmor/parameters/enabled**
Hide two files owned by the host from the LXD containers. Containers cannot disable AppArmor or set the size of connection tracking table[8]. [Kubeproxy will try to change the hashsize](https://github.com/kubernetes/kubernetes/blob/dae5ac482861382e18b1e7b2943b1b7f333c6a2a/cmd/kube-proxy/app/conntrack.go#L42).

### Conclusions 
Hands down, this is not a secure setup. There are a few security mechanisms we have disabled:
- AppArmor [11]
- Namespaces (privileged containers) [12]
- Linux capabilities [13]

Tightening security would require some trial and error and it will probably end up being a solution tailored to your specific needs. Charmed Kubernetes cannot account for the setup of the host machine and the access requirements of the containers running inside the LXD nodes. Having said that we are open to any suggestions on improving the security aspect of the LXD provider.

### Resources

* [0] Container profile parameters: https://github.com/lxc/lxd/blob/master/doc/containers.md
* [1] Container nesting: https://stgraber.org/2012/05/04/lxc-in-ubuntu-12-04-lts/ 
* [2] Where are lxc containers security borderlines? https://askubuntu.com/questions/342388/where-are-lxc-containers-security-borderlines
* [3] Disable apparmor on lxd containers: https://github.com/lxc/lxd/issues/3096
* [4] Capabilities https://stgraber.org/2014/01/01/lxc-1-0-security-features/
* [5] Mount proc and sys in privileged containers: https://github.com/lxc/lxd/issues/3042
* [6] Unrivileged containers: https://unix.stackexchange.com/questions/177030/what-is-an-unprivileged-lxc-container/177031#177031
* [7] Privileged containers: http://blog.benoitblanchon.fr/lxc-unprivileged-container/
* [8] Connections tracking: https://wiki.khnet.info/index.php/Conntrack_tuning
* [9] Lxc Security https://wiki.ubuntu.com/LxcSecurity
* [10] Docker in lxd https://stgraber.org/2016/04/13/lxd-2-0-docker-in-lxd-712/
* [11] AppArmor https://wiki.ubuntu.com/AppArmor
* [12] Namespaces https://www.systutorials.com/docs/linux/man/7-namespaces/
* [13] Linux capabilities http://man7.org/linux/man-pages/man7/capabilities.7.html
