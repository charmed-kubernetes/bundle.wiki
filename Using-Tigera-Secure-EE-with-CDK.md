NOTE: Support for Tigera Secure EE in CDK is in very early stages of development. Expect changes as development progresses.

# Background

Tigera Secure EE is a software-defined network solution that can be used with Kubernetes. For those familiar with Calico, Tigera Secure EE is essentially Calico with enterprise features on top.

Support for Tigera Secure EE in CDK is provided in the form of a tigera-secure-ee subordinate charm, which can be used instead of flannel or calico.

# Deploying CDK with Tigera Secure EE

Before you start, you will need:
* Tigera Secure EE license key
* Tigera private Docker registry credentials (provided as a Docker config.json)

NOTE: Tigera Secure EE's network traffic, much like Calico's, is filtered on many clouds. It should work on MaaS, and can work on AWS with special configuration (to be documented later).

To start, deploy CDK with Tigera Secure EE:

```
juju deploy cs:~cynerva/kubernetes-tigera-secure-ee-10
```

Configure the tigera-secure-ee charm with your license key and registry credentials:

```
juju config tigera-secure-ee \
  license-key=$(base64 -w0 license.yaml) \
  registry-credentials=$(base64 -w0 config.json)
```

Wait for the deployment to settle before continuing on.

# Adding storage for elasticsearch-operator

The tigera-secure-ee charm deploys elasticsearch-operator into Kubernetes, which requires a StorageClass to create persistent volumes.

For testing purposes, you can create a StorageClass using the hostpath provisioner. Create a file named `elasticsearch-storage.yaml` containing the following:

```
# This manifest implements elasticsearch-storage using local host-path volumes.
# It is not suitable for production use; and only works on single node clusters.
# For production or multinode clusters, use a different elasticsearch-storage implementation.

kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: elasticsearch-storage
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: kubernetes.io/host-path

---

apiVersion: v1
kind: PersistentVolume
metadata:
  name: tigera-elasticsearch-1
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /var/tigera/elastic-data/1
  persistentVolumeReclaimPolicy: Recycle
  storageClassName: elasticsearch-storage

---

apiVersion: v1
kind: PersistentVolume
metadata:
  name: tigera-elasticsearch-2
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /var/tigera/elastic-data/2
  persistentVolumeReclaimPolicy: Recycle
  storageClassName: elasticsearch-storage
```

Apply elasticsearch-storage.yaml:

```
kubectl apply -f elasticsearch-storage.yaml 
```

Once you have a StorageClass available, delete the existing PVC and pods so Kubernetes will recreate them using the new StorageClass:
```
kubectl delete pvc -n calico-monitoring es-data-es-data-tigera-elasticsearch-default-0
kubectl delete pvc -n calico-monitoring es-data-es-master-tigera-elasticsearch-default-0
kubectl delete po -n calico-monitoring es-data-tigera-elasticsearch-default-0
kubectl delete po -n calico-monitoring es-master-tigera-elasticsearch-default-0
```


For a more production-ready storage solution, consider deploying Ceph with CDK, as documented here: https://www.ubuntu.com/kubernetes/docs/storage

# Accessing cnx-manager

The cnx-manager service is exposed as a NodePort on port 30003. Run the following command to open port 30003 on the workers:

```
juju run --application kubernetes-worker open-port 30003
```

Then connect to `https://<kubernetes-worker-ip>:30003` in your web browser. Use the Kubernetes admin credentials to log in (you can find these in the kubeconfig file created on kubernetes-master units at `/home/ubuntu/config`).

# Accessing kibana

The kibana service is exposed as a NodePort on port 30601. Run the following command to open port 30601 on the workers:

```
juju run --application kubernetes-worker open-port 30601
```

NOTE: Please be advised that Kibana does not require credentials to use. Don't open this port if your kubernetes-worker units are exposed on a network you do not trust.

Then connect to `http://<kubernetes-worker-ip>:30601` in your web browser.

# Using a private Docker registry

NOTE: There is currently an open issue that makes it impossible to run with a private registry. See https://github.com/juju-solutions/layer-tigera-secure-ee/issues/6

For a general introduction to using a private Docker registry with CDK, please refer to the following documentation: https://www.ubuntu.com/kubernetes/docs/docker-registry

In addition to the steps documented there, you will need to configure Tigera Secure EE to use your registry:

```
export IP=`juju run --unit docker-registry/0 'network-get website --ingress-address'`
export PORT=`juju config docker-registry registry-port`
export REGISTRY=$IP:$PORT
juju config tigera-secure-ee registry=$REGISTRY
```