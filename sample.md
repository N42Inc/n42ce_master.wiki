##  Why automated monitoring of Services and applications in a swarm cluster matters!!!

* The answer is Straightforward. Running software in production without monitoring is like driving without visibility: you have no idea if you’re about to crash, or how to stay on the road.
* The need for monitoring is very crucial for safe deployments in production.So the monitoring address the following Solution:
       - Monitoring application performance helps you to identify bottlenecks or errors of your application.
* With the acceleration of dynamic infrastructures like containers,the challenges to monitor these dynamic environments also increasing proportionally. 
 
###  Challenges of operating Modern applications:

Operating modern apps in dynamic environments is complex, requires highly skilled teams with custom tooling, and is time consuming.
Operational complexity originates because of these challenges:
* Modern apps are elastic, scale out and run on ephemeral infrastructure needing dynamic monitoring
* Scale & complexity of modern apps make manual diagnosis time-consuming or impossible leading to a need for realtime
  automated diagnostics and contextual analytics
* Dynamic and changing interactions in modern apps lead to unpredictable performance needing fine grain Dynamic SLAs

## The N42 Solution

* N42 provides Real-time Diagnostics and SLA monitoring for Modern Applications with integrations into Cluster Management.
* Ops42 addresses the operational challenges faced by enterprises with a number of advantages over conventional      application performance management and monitoring solutions, including the ability to provide:
     
       - Dynamic Environments: High Fidelity & Low-touch Monitoring
       - Scale & Complexity: Real-time Diagnostics & Contextual Analytics.
       - Predictable Performance: Fine-grain Dynamic SLAs.

[User Guide](https://github.com/N42Inc/n42ce_master/wiki/N42Ops-User-Interface--Overview): N42Ops overview page gives a quick view on the features available for dynamic docker container monitoring and SLA performance analytics.<br />
* The N42 Docker Agent could simply collect all container metrics and containers application dependency.Application dependency visualize the how containers talking each other.

* The Control Plane shown below:

![screenshot_1](https://cloud.githubusercontent.com/assets/16559413/15564340/e80d1b56-232e-11e6-960e-b3d216975d7e.png)

## Details we provide by Monitoring a Cluster:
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
* Swarm cluster monitoring (servers and containers)
* Generates the container topology by analysing the traffic in between the containers(even there are in different nodes) and also identifies services in those container
* <strong>Zero configuration, zero integration — just launch and go!</strong>
* Automatically detects applications, containers, hosts.

## Deployment steps:
* Send a mail to info@networks42.com for the key (We will reply back with login crediantials)
* wget -O n42inc_communityedition.sh https://raw.githubusercontent.com/N42Inc/docker-compose/master/n42inc_communityedition.sh && sudo bash n42inc_communityedition.sh <<key>>
* Log into http://54.67.112.100:8080/  with provided crediantials

## Requirements:
* Docker Compose
* Python 2.7
* Port should open your firewall
    * Port:6379,  IP: 52.73.171.150
    * Port:4343,  IP: 52.8.104.253

## Working:
* The container “n42ce_master”,  listens the swarm events and notifies the “n42ce_slave” container if there is an event such as start, stop, creat. Thus, it should be in swarm master node.
* The container “n42ce_slave”,  monitor the containers in the node which yields two info.<br />
<strong>Container Metrics</strong>: Continuously collects the data such as CPU, memory, etc of containers in the node and pushes to TSDB.<br />
<strong>Topology Discovery</strong>: Generates the container topology by analysing the traffic in between the containers(even there are in different nodes) and also identifies services in those container by using TCP port and docker labels,  once a container is launched in cluster i.e. notification from n42ce_master.
