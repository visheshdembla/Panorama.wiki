Jenkins Setup for CICD 

Jenkins URL: [http://149.165.171.218:8080/](http://149.165.171.218:8080/)

1. Navigate to Jenkins and click on 'Manage Jenkins'

2. Search and Install the following plugins from 'Available' Tab 
* Docker 
* Nodejs
* SSH
* Publish over SSH
* Git

3. Restart Jenkins to apply the installed plugins

Click on Global Configuration Tool

1. Add Git installation
Name: Default
Path to Git executable: git

2. Add NodeJS installations
Name: node

3. Add dockerhub credentials by following this [link](https://medium.com/swlh/jenkins-pipeline-to-create-docker-image-and-push-to-docker-hub-721919512f2)
Follow this tutorial to add your Docker credentials to ensure after the image is built, it is pushed to dockerhub.

4. Create a Job by selecting 'New Item'
* Enter Name
* Select Pipeline Job
* From Build Triggers select GitHub hook trigger for GITScm polling

Follow the instructions for the Pipeline part,

* Definition: Pipeline script from SCM
* SCM: git
* Repository URL: [https://github.com/airavata-courses/Panorama](https://github.com/airavata-courses/Panorama)
* Branches to build: */appName-cd 
  panorama-cd
  auth-cd 
  user-cd
  session-cd
  session-log-cd
  image-cd
  gateway-cd
* Script Path: auth-service/jenkinsFile (or any service)
* Lightweight checkout: Checked
* Save
