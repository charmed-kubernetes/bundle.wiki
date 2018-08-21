CDK officially supports the most recent three (3) minor releases of Kubernetes. For example, at the time of this writing, the [latest stable release of Kubernetes](https://github.com/kubernetes/kubernetes/releases) is 1.11.2, which means that CDK supports versions 1.11.x, 1.10.x, and 1.9.x.

## Getting Version Info
To check which versions are available, use the `snap info` command as seen below. Keep in mind that although `snap info` enumerates all available versions, only the latest three stable versions are officially supported. In the output below, note that 1.12 and 1.13 are not officially supported because they do not have a stable release, and versions older than 1.9.x are not supported because they are not one of the most recent three stable versions.

```
$ snap info kube-apiserver
name:      kube-apiserver
summary:   kube-apiserver
publisher: canonical
contact:   snaps@canonical.com
license:   Other Open Source
description: |
  kube-apiserver
snap-id: KMZLusdClmUyLXAjjcI4sVnpjk1kM653
channels:                                   
  stable:         1.11.2         (442) 26MB -
  candidate:      1.11.2         (442) 26MB -
  beta:           1.11.2         (442) 26MB -
  edge:           1.11.2         (442) 26MB -
  1.10/stable:    1.10.6         (439) 25MB -
  1.10/candidate: 1.10.7         (445) 25MB -
  1.10/beta:      1.10.7         (445) 25MB -
  1.10/edge:      1.10.7         (445) 25MB -
  1.11/stable:    1.11.2         (442) 26MB -
  1.11/candidate: 1.11.2         (442) 26MB -
  1.11/beta:      1.11.2         (442) 26MB -
  1.11/edge:      1.11.2         (442) 26MB -
  1.12/stable:    –                         
  1.12/candidate: 1.12.0-beta.0  (443) 27MB -
  1.12/beta:      1.12.0-beta.0  (443) 27MB -
  1.12/edge:      1.12.0-beta.0  (443) 27MB -
  1.13/stable:    –                         
  1.13/candidate: 1.13.0-alpha.0 (444) 27MB -
  1.13/beta:      1.13.0-alpha.0 (444) 27MB -
  1.13/edge:      1.13.0-alpha.0 (444) 27MB -
  1.5/stable:     1.5.5          (3)   17MB -
  1.5/candidate:  1.5.5          (3)   17MB -
  1.5/beta:       1.5.5          (3)   17MB -
  1.5/edge:       1.5.5          (3)   17MB -
  1.6/stable:     1.6.13         (233) 21MB -
  1.6/candidate:  1.6.13         (233) 21MB -
  1.6/beta:       1.6.13         (233) 21MB -
  1.6/edge:       1.6.13         (233) 21MB -
  1.7/stable:     1.7.16         (395) 24MB -
  1.7/candidate:  1.7.16         (395) 24MB -
  1.7/beta:       1.7.16         (395) 24MB -
  1.7/edge:       1.7.16         (395) 24MB -
  1.8/stable:     1.8.15         (435) 23MB -
  1.8/candidate:  1.8.15         (435) 23MB -
  1.8/beta:       1.8.15         (435) 23MB -
  1.8/edge:       1.8.15         (435) 23MB -
  1.9/stable:     1.9.10         (441) 24MB -
  1.9/candidate:  1.9.10         (441) 24MB -
  1.9/beta:       1.9.10         (441) 24MB -
  1.9/edge:       1.9.10         (441) 24MB -
```

## Upgrading
To upgrade your cluster to a newer version, see the [CDK Upgrade Guide](https://kubernetes.io/docs/getting-started-guides/ubuntu/upgrades/).