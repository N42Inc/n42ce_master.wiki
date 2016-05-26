The Objective of N42s solution is to provide:
*     low touch fine grained monitoring to support 
*     business reliability and predictability (Business SLA & Policies) to
*     mission critical workloads in a dynamic, distributed and shared environments

[User Guide](https://github.com/N42Inc/n42ce_master/wiki/N42Ops-User-Interface--Overview): N42Ops overview page gives a quick view on the features available for dynamic docker container monitoring and SLA performance analytics.<br />
* The N42 Docker Agent could simply collect all container metrics and containers application dependency.Application dependency visualize the how containers talking each other.

* The Control Plane shown below:

![screenshot_1](https://cloud.githubusercontent.com/assets/16559413/15564340/e80d1b56-232e-11e6-960e-b3d216975d7e.png)



##Automated Monitoring of Services & Applications in Swarm Cluster
Dockerhub: https://hub.docker.com/u/n42inc/
Github: https://github.com/N42Inc

* Dynamic Topology Discovery - We don’t have to configure a new service or container is added. 
* Calculation of Thresholds for Key KPIs - Whenever a new container is discovered - dynamically update the thresholds.  * * KPIs are set by Configuration per service. 
* KPI Dashboards - Configuration through changing the CSV file.
* Content Transactions search.
* Automatic Application Health. 
* Contextual Diagnosis  - Load and error rate. 
It provides monitoring of your containers , visual map of applications on containers and  multilayer views of  containers.

## Features
* Swarm cluster monitoring (servers and containers on servers)

### Topology discovery:
* Generates the container topology by analysing the traffic in between the containers(even there are in different nodes) and also identifies services in those container
* Zero configuration, zero integration — just launch and go!
* Automatically detects applications, containers, hosts.
* No kernel modules, no agents, no special libraries, no coding.

## Deployment steps:
* Drop a mail to info@networks42.com for the key
* Launch n42inc/n42ce_master on swarm master node and change the key environment variable with provided key<br />
	<em>docker run --net=host   -e key=carbon -it --name=n42ce_master -d  n42inc/n42ce_master:latest<\em><br />
* Launch n42inc/n42ce_slave  launch on swarm slave node’s change key environment variable with provided key<br />
	<em>docker run --net=host --privileged --volume=/var/lib/docker/:/var/lib/docker:ro    --volume=/:/n42/  --volume=/sys/fs/cgroup/:/sys/fs/cgroup/:ro -e key=carbon  -it --name=n42ce_slave -d  n42inc/n42ce_slave:latest</em><br />
* Port opens on firewall:<br />
     <strong>On swarm master node </strong> :<br />
         redis: Port:6379  IP: 52.73.171.150<br /> 
    <strong> On swarm slave nodes </strong>:<br /> 
	redis: Port:6379  IP: 52.73.171.150<br />   
 	tsdb : Port:4343  IP: 52.8.104.253<br />
* Log into http://54.67.112.100:8080/  with provided crediantials.

## Working:
* The container “n42ce_master”,  listens the swarm events and notifies the “n42ce_slave” container if there is an event such as start, stop, creat. Thus, it should be in swarm master node.
* The container “n42ce_slave”,  monitor the containers in the node which yields two info.<br />
<strong>Container Metrics</strong>: Continuously collects the data such as CPU, memory, page faults, etc of containers in the node and pushes to TSDB.<br />
<strong>Topology Discovery</strong>: Generates the container topology by analysing the traffic in between the containers(even there are in different nodes) and also identifies services in those container by using TCP port and docker labels,  once a container is launched in cluster i.e. notification from n42ce_master.
* Launch this container in slave nodes of swarm

 