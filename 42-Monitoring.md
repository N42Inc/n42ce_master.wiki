* The Login page of N42 is shown below.
![login](https://cloud.githubusercontent.com/assets/16559413/15565353/a2c92a0e-2337-11e6-938d-c74a978d1334.png)

The 42Monitoring **Summary** page shows the current state of application and infrastructure in relation to the established SLA expectations. Additionally, it acts as a central dash board that displays health status that are directly correlated to the services and infrastructure. Health status and business service guarantee can be viewed based on the **System Load**, **Performance**, **Reliability**, **Security** and **Availability**. The health of the services and servers are color coded:
* **Green** shows that the system is in optimal performance.

* **Red** shows that the system is not available.

* **Yellow** shows that the system is on overload and CPU is in its maximum capacity.

The n42 monitoring page is shown in below, By clicking SLA Summary page and by selecting application from view tab  we will see the services running and the number of instances of each service.
![application_dropdown](https://cloud.githubusercontent.com/assets/16559413/15565422/3cd9e9da-2338-11e6-94de-e38e779b3213.png)

Here the SLA summary page is  without graphs.
![slasummary_without_graph](https://cloud.githubusercontent.com/assets/16559413/15565451/6d8284de-2338-11e6-93a0-6938ffc5e889.png)
* To understand more about the **Services**, using **Apache Service** as an example.
* Clicking on the **Hosts** value **5** for Apache, user can see the list of instances that are running and the status of their health and  alerts.
![slasummary_apache_vms](https://cloud.githubusercontent.com/assets/16559413/15565562/28f81e2c-2339-11e6-9daf-9479cbc42314.png)

* By clicking on each service, we can see the response time and cpu utilization of that particular service.
* The cpu utilization of apache service is as follows.
![slasummary_apache_vm_cpu_util](https://cloud.githubusercontent.com/assets/16559413/15565636/aa841572-2339-11e6-9607-a044987fc538.png)
*The response time is as follows.
![slasummary_with_apache_responsetime](https://cloud.githubusercontent.com/assets/16559413/15565668/d2552eec-2339-11e6-9196-880e34152f5f.png)

