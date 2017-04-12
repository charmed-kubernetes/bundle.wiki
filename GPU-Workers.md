This doc describes the steps necessary to deploy and use a GPU-enabled k8s node on AWS.

```
# Deploy CDK

# Note: In order to use GPU hardware on AWS (p2 instances), your cluster must be
# deployed in a VPC. If your AWS account doesn't have a default VPC, you'll need
# to specify one either at bootstrap time, or when you create the model in which
# your cluster is deployed. This example uses my vpc-id - yours will be different.
juju bootstrap --config "vpc-id=vpc-924fc7f6" --constraints "cores=4 mem=16G root-disk=64G" aws/us-east-1 k8s
juju deploy --channel candidate canonical-kubernetes

# Add a new worker on gpu hardware
juju deploy cs:~containers/kubernetes-worker kubernetes-worker-gpu --channel candidate --constraints "instance-type=p2.xlarge"

# Relate the new worker to other components
juju relate kubernetes-worker-gpu:kube-control kubernetes-master:kube-control
juju relate kubernetes-worker-gpu:certificates easyrsa:client
juju relate kubernetes-worker-gpu:cni flannel:cni
juju relate kubernetes-worker-gpu kubeapi-load-balancer

# ...wait for workload status to become active…

# Download kube config
juju scp kubernetes-master/0:config ~/.kube/config

# Install kubectl locally
snap install kubectl --classic

# Download a gpu-dependent job spec
wget -O /tmp/nvidia-smi.yaml https://raw.githubusercontent.com/madeden/blogposts/master/k8s-gpu-cloud/src/nvidia-smi.yaml

# Create the job
kubectl create -f /tmp/nvidia-smi.yaml

# You should see a new nvidia-smi-xxxxx pod created
kubectl get pods

# Wait a bit for the job to run, then view logs; you should see the
# nvidia-smi table output
kubectl logs $(kubectl get pods -l name=nvidia-smi -o=name -a)
```