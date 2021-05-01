# Milestone 5

## Cloud Native Compliance Deployment



In order to handle requests in cases when IU JetStream is down, we are re-deploying our application on TACC Cloud. To re-route requests towards the TACC Cloud, in case the IU cloud is down, we are making use of NGINX.

### TACC Deployment

For TACC deployment, we cloned the exact replica of our setup on IU with a CentOS distribution running OpenShift, keeping all the attributes of the VM same.

The IP for TACC VM is `129.114.16.204`. In case the evaluation requires access to the VM, please reach out to Vishesh.

### Jenkins

To achieve simultaneous deployment to both the TACC and IU cloud applications, we made changes to each the Jenkinsfile of each application, with one additional step, to deploy the application to TACC.

Apart from this, we needed to configure Jenkins with the IP of TACC instance and provide access to Jenkins in the TACC VM via SSH.

### NGINX

With NGINX, we can achieve this functionality using the virtual server functionality. Here, we create an upstream server with the IP addresses of both the IU Cloud and the TACC Cloud and NGINX takes care of health checks to the systems as well as making sure that requests are routed to the server which is live.


### Deployment

NGINX was not deployed separately, but used directly within the container of the UI. This is because NGINX was already in use in the UI container and we were able to reuse it to achieve our desired use-case.

### Explored Options

#### Istio

We also wanted to get hands on experience of trying the same with Istio Service Mesh on Kubernetes, however, since our deployment was based on OpenShift, we had to use the oc profile of Istio. On trying to set up the service mesh, we had to invest one full day, which did not return any fruitful results. In the end, we had a fallback in place with NGINX so we relied on that to figure out the requirements.



## Testing

To test the application, we the replicas of the gateway of a cluster to 0 and check if the gateway is accessible or not. We can do this via the Postman Requests for the service included in repository.

Command to set the replica of gateway-service to `0`

> kubectl scale --replicas=0 deployment/gateway-deploy

Once that was done, all we need to do is fire up the UI and check if the application is running properly.

Following are some of the important URLs that would be required for the testing:

Cluster 1: `149.165.171.5`

Cluster 2: `129.114.16.204`

SSH Command: `ssh centos@<clusterIP>`

Postman Collection: [Link](https://github.com/airavata-courses/Panorama/blob/dev/Gateway%20Testing.postman_collection.json)

Front-End IP: `149.165.171.5:30800` and  `129.114.16.204:30800`


Gateway IP: `149.165.171.5:30200` and  `129.114.16.204:30200`

Jenkins Instance: `http://149.165.171.218:8080/`

Please reach out to Vishesh in case of any further clarifications.


### Other changes done as part of this milestone

Following are some of the changes done with this milestone.

1. Implemented `share-service` backend service to allow users to share and unshare images with other images.

2. Fixed the persistent DNS resolution issue with the Kubernetes setup.

3. Migrated `image-service` from `SQLite` to `MongoDB`

4. Made changes to the UI to complete some of the left over functionalities from the previous release.

5. Started working on `notification-service` that is supposed to work with asynchronous communication using `RabbitMQ` with `share-service`.

6. Fixed a long running security access issue with OpenShift containers by figuring out the appropriate permissions required to run containers as root.

7. Fixed issues that were pending due to delay in service integration from previous milestone which required multiple code changes.


 