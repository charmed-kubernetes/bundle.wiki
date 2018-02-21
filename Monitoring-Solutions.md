## External to Kubernetes
The recommended solution for analyzing metrics in a CDK cluster centers around Prometheus.  The applications used in this stack include the following:

 - grafana: web interface for metric-related dashboards
 - prometheus: metric collector and time series database
 - telegraf: forwards host metrics to prometheus

The conjure-up spell for CDK includes a Monitoring addon that will deploy and configure these applications.  The same steps may also be performed using Juju on the command line.  Both methods are described in the [Monitor your Kubernetes Cluster](https://medium.com/@kwmonroe/monitor-your-kubernetes-cluster-a856d2603ec3) blog post.

## Self-hosted Monitoring Solutions
In addition to the Prometheus based monitoring solution, CDK comes with two self hosted monitoring addons: the Kubernetes dashboard and the heapster-influxdb-grafana addon. Both of those Kubernetes monitoring tools are part of the upstream Kubernetes offering. You can access them by first invoking `kubectl proxy` and pointing your browser to either:
  - Kubernetes dashboard: http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/ or,
  - Self hosted heapster-influxdb-grafana monitoring: http://localhost:8001/api/v1/proxy/namespaces/kube-system/services/monitoring-grafana/?orgId=1

To find out more about the two self-hosted monitoring solutions you can visit the home pages of the [Kubernetes dashboard](https://github.com/kubernetes/dashboard) and [heapster-influxdb-grafana](https://github.com/kubernetes/heapster) projects. 

Both these tools can be switched on/off via the `enable-dashboard-addons` config on the kubernetes-master charm: 

```
juju config kubernetes-master enable-dashboard-addons=false
```