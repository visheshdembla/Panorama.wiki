A Grafana dashboard is a powerful open source analytical and visualization tool that consists of multiple individual panels arranged in a grid. 
Using Grafana we can create dashboards from Prometheus metrics to monitor the kubernetes cluster. we have written all the PromQL queries for the dashboards.

### Tasks accomplished:

* Deployed grafana on kubernetes.

* Created deployment using yaml file.

* Created service using yaml file.

* Created dashboard for nodes, containers and performance monitoring.

CPU Memory Graphs

![CPU Memory Dashboard](https://github.com/airavata-courses/Panorama/blob/prometheus/prometheus/grafananodeexporterdashboardcpumemory.JPG)

File Size Graphs

![File Size Dashboard](https://github.com/airavata-courses/Panorama/blob/prometheus/prometheus/grafananodeexporterdashboardfilesize.JPG)

Network Parameters Graphs

![Network parameters Graph](https://github.com/airavata-courses/Panorama/blob/prometheus/prometheus/grafananodeexporterdashboardnetworkparameters.JPG)

Node exporter Graphs

![Node Exporter Metrics Dashboard](https://github.com/airavata-courses/Panorama/blob/prometheus/prometheus/grafananodeexporterdashboardnodeexportermetrics.JPG)