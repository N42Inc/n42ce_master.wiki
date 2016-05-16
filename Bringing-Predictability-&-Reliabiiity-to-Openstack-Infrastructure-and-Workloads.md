####Introduction to Openstack Infrastructure

AxN42 Openstack, is a software product that brings predictable performance and service guarantee for cloud deployments and virtualized workloads. OpenStack is a cloud operating system that controls large pools of compute, storage, and networking resources throughout a datacenter, all managed through a dashboard that gives administrators control while empowering their users to provision resources through a web interface. The services under AXn42 Openstack features:

![Screen shot of Openstack](https://github.com/networks42/N42/wiki/images/Openstack.png)
![Screen shot of Services](https://github.com/networks42/N42/wiki/images/services.png)


* **Nova** - Nova is designed to manage and automate the provisioning of compute resources. Nova supports virtualization technologies including KVM, Xen, ESX and Hyper-V, and it can run on bare-metal and high performance computing configurations too.
* **Neutron** -  Neutron manages the networking associated with OpenStack clouds. Neutron allows for dedicated or floating IP addresses  and  supports the OpenFlow software defined networking protocol and plugins are available for services such as intrusion detection, load balancing and firewalls.
* **Swift** - OpenStack Object Storage (Swift) is a scalable redundant storage system. Objects and files are written to multiple disk drives spread throughout servers in the data center, with the OpenStack software responsible for ensuring data replication and integrity across the cluster.
* **Cinder** -OpenStack Block Storage (Cinder) provides persistent block-level storage devices for use with OpenStack compute instances. The block storage system manages the creation, attaching and detaching of the block devices to servers. Block storage volumes are fully integrated into OpenStack Compute and the Dashboard allowing for cloud users to manage their own storage needs.
* **Glance** - One of the key benefits to a cloud platform is the ability to spin up virtual machines quickly when users request them. Glance helps accomplish this by creating templates for virtual machines.
* **Keystone** - Keystone is the primary tool for user authentication and role-based access controls in OpenStack clouds.
* **Ceilometer** - Ceilometer is a telemetry system that allows administrators to track usage of the OpenStack cloud, including which users accessed which resources, as well as aggregate data about the cloud usage as a whole.
* **Horizon** - OpenStack Dashboard (Horizon) provides administrators and users a graphical interface to access, provision, and automate cloud-based resources. The design accommodates third party products and services, such as billing, monitoring, and additional management tools.


####AxN42 Features And Benefits

* **42 Monitoring:**  42 Monitoring acts as a central dashboard to show the current state of application and infrastructure in relation to the established SLA expectations. Health status and business service guarantee can be viewed based on the System Load, Performance, Reliability, Security and Availability. This information can be used by end users to infer and measure per service guarantee and KPIs, track and predict KPI deviations and provide a converged KPI visualization, monitoring and analytics.
* **Multi-Layer:** Provides real-time diagnostics on the layer that is causing problem and also provides health fingerprinting with domain rules and machine learning. The Multi-Layer  gives the user a view of the distributed services that are running and also provides a view of the virtual server that is interacting with each of those services.
Multi-Layer gives a detailed information about the lists of sub component that make a particular service and a full view of all the possible dependencies that are affecting the health of a particular service
* **Log Search:** Enables integrated contextual log search for KPI deviations. All errors and violations are systematically logged in a central repository and are available for review and analysis through the  Contextual Log Search feature. The simple and intuitive search bar allows users to query on SLA violations pertaining to an application or infrastructure.
* **Root Cause:** Provides information on an alert or deviation from SLA.
* **Analytics Plugin:**  Allows 3rd party intelligence via this feature.

####Benefits of Openstack:
* Network Agitlity.
* Cost Savings.
* Proven Implementation.
* Open standard.

####Challenges in Openstack Infrastructure:
* Openstack Infrastructure Operations & Challenges: PaaS & SaaS providers need to guarantee that the workloads running in Openstack will be able to maintain performance level with zero levels of intrusions and optimal levels of CPU utilization.
* Diagnostic Challenges: Enforcing real-time diagnostics of SLA violations.
* Performance & Security: Real-time health scoring, predicting SLA deviation & causes and resources and capacity planning.

![Screen shot of SLA](https://github.com/networks42/N42/wiki/images/AxN42SLA.png)

####Effective Solutions for Openstack Deployment.
* **Solution Features:**
 1.  Set SLAs based on performance, availability and security.
 2.  Identify tenant SLA to component dependencies. 
 3.  Contextual log search.
 4.  Active diagnostics.
 5.  Inbuilt compute, storage and network analytics & CLI plugin support.


* **Solution Framework:**

![Screen Shot of Reliability](https://github.com/networks42/N42/wiki/images/AxN42%20Solution.png)

####Customer case studies.
* Deployment Architecture
* Data collection Architecture:
* Analytics Engine:
* Enforcement Engine: