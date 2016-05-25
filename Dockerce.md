The user sign in 
![login](https://cloud.githubusercontent.com/assets/16559413/15530139/3291d73a-2270-11e6-9585-088da78535e7.png)

Once we logged in we can see the summary page without graphs
![slasummary_without_graph](https://cloud.githubusercontent.com/assets/16559413/15531010/7b59e6b0-2275-11e6-86e5-2224bd4d136f.png)

The 42Monitoring **Summary** page shows the current state of application and infrastructure in relation to the established SLA expectations. Additionally, it acts as a central dash board that displays health status that are directly correlated to the services and infrastructure. Health status and business service guarantee can be viewed based on the **System Load**, **Performance**, **Reliability**, **Security** and **Availability**. The health of the services and servers are color coded:
* **Green** shows that the system is in optimal performance.

* **Red** shows that the system is not available.

* **Yellow** shows that the system is on overload and CPU is in its maximum capacity.

By selecting the application. we can see the application infrastructure.

![application_dropdown](https://cloud.githubusercontent.com/assets/16559413/15530144/3ecce418-2270-11e6-822c-9ac53af010bd.png)

In this summary page we can see the apache vm cpu utilization.
![slasummary_apache_vm_cpu_util](https://cloud.githubusercontent.com/assets/16559413/15530880/ac3c72da-2274-11e6-9fd8-c830c0fdff38.png)

By clicking on Hosts, we can see the number of apache instances running.
![slasummary_apache_vms](https://cloud.githubusercontent.com/assets/16559413/15530927/f9558eee-2274-11e6-94ab-5572d6705fa1.png)

We can also see the response time of apache service.
![slasummary_with_apache_responsetime](https://cloud.githubusercontent.com/assets/16559413/15530963/2bdf0f66-2275-11e6-81fc-3a5dd41fa5c6.png)

In Mutlilayer page we can see the detailed view of communications between the applications.
![multilayer_model1](https://cloud.githubusercontent.com/assets/16559413/15531098/08aa55a4-2276-11e6-975d-8657d88d7adf.png)

The rearranged view of Multilayer for better view of application flow is as follows.
![multilayer_model1_rearranged](https://cloud.githubusercontent.com/assets/16559413/15531150/5557fb72-2276-11e6-8cf5-b102f1a4dff1.png)

In Virtual Network tab,We can see the infrastructure tree .
![virtualnetwork_1](https://cloud.githubusercontent.com/assets/16559413/15549333/b4c5647a-22c9-11e6-855c-b4a51bb1d531.png)

Once the docker swarm is configured .We can see the detialed veiw of nodes in the cluster.Also the containers running
each node.To have more insight we can check Status of each container like its memory,Cpu and so on
![virtualnetwork_2](https://cloud.githubusercontent.com/assets/16559413/15549382/e5987be6-22c9-11e6-80fb-4dbb5ee29367.png)

We can see the sub components health of the service.The Haproxy service subcomponent health looks like.

![multilayer_haproxy_model2](https://cloud.githubusercontent.com/assets/16559413/15548516/6b839d48-22c6-11e6-978e-aa84cfbb3f0d.png)

![multilayer_haproxy_model2_service_instance](https://cloud.githubusercontent.com/assets/16559413/15548656/01825cee-22c7-11e6-9b3c-42d10600aee4.png)

The Multilayer view of a service gives the clean idea on what metrics the actual service health depends on.
![multilayer_model3](https://cloud.githubusercontent.com/assets/16559413/15548707/47eb6482-22c7-11e6-8ce2-e7a6f1ea2445.png)

We can see the Cpu utilization of each node in multilayer.
![multilayer_model3_node_cput_util](https://cloud.githubusercontent.com/assets/16559413/15548789/90270fb2-22c7-11e6-8e24-6b52b9f1cebf.png)

Haproxy response times in Multilayer view
![multilayer_model3_haproxy_responsetime](https://cloud.githubusercontent.com/assets/16559413/15548966/129b7578-22c8-11e6-9e84-1a1159ccab27.png)

The SubSLA view for haproxy service is as follows.
![subsla_haproxy_model2](https://cloud.githubusercontent.com/assets/16559413/15549132/da2b9c62-22c8-11e6-8bb8-742c55184604.png)

In the SubSLA page,we can the communication path of Haproxy VM ,to which service it is talking to.
![subsla_haproxy](https://cloud.githubusercontent.com/assets/16559413/15549068/855ab4de-22c8-11e6-8d61-932202d86dc1.png)

We can the response time for each url in the following screen.
![subsla_haproxy_callurls](https://cloud.githubusercontent.com/assets/16559413/15549101/afd9198a-22c8-11e6-9751-99ae05ff9171.png)

All errors and violations are systematically logged in a central repository and are available for review and analysis through the **Log Search** feature.  The simple and intuitive search bar allows users to query on SLA violations pertaining to an application or infrastructure.

![logsearch_1](https://cloud.githubusercontent.com/assets/16559413/15549210/3b43e126-22c9-11e6-9dd1-af75f3adf770.png)