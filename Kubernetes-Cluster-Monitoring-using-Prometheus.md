# Prometheus Monitoring Setup for Kubernetes Cluster

Prometheus is an open-source monitoring framework. It provides monitoring capabilities for the Kubernetes container orchestration platform.
We have used prometheus, grafana, kube state metrics and node exporter for our monitoring setup

### Key features of prometheus are:

* Metric Endpoint: The systems that you want to monitor using Prometheus should expose the metrics on an /metrics endpoint.

* Metric Collection: Prometheus uses the pull model to retrieve metrics over HTTP. 

* Prometheus Exporters: Exporters are libraries which converts existing metric from third-party apps to Prometheus metrics format.

* PromQL: Prometheus comes with PromQL, a very flexible query language that can be used to query the metrics in the Prometheus dashboard. 

* TSDB: Prometheus uses TSDB for storing all the data. By default, all the data gets stored locally.

### Tasks accomplished:

* Deployed prometheus on kubernetes cluster for monitoring the infrastructure components

* Created namespace and cluster role

* Created a Config Map To Externalize Prometheus Configurations

* Created a Prometheus Deployment

* Exposed Prometheus as a Service using NodePort 

Prometheus Dashboard

![Prometheus Dashboard](https://github.com/airavata-courses/Panorama/blob/prometheus/prometheus/prometheusdashboard.JPG)

Graph for http request

![HTTP request Graph](https://github.com/airavata-courses/Panorama/blob/prometheus/prometheus/prometheusdashboardhttprequest.JPG)

Graph for http response bytes

![HTTP Response Bytes Graph](https://github.com/airavata-courses/Panorama/blob/prometheus/prometheus/prometheusdashboardhttpresponsebytes.JPG)

Graph for request handling

![Request handle Graph](https://github.com/airavata-courses/Panorama/blob/prometheus/prometheus/prometheusdashboardmetrichandlerrequest.JPG)