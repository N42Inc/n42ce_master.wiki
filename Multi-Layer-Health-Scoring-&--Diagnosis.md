* The **Mutli-Layer** tab gives the user a view of the distributed services that are running and also provides a view of  the virtual server that is interacting with each of those services
![multilayer_model1](https://cloud.githubusercontent.com/assets/16559413/15565939/bcc6016c-233b-11e6-8ac5-568d25853eef.png)

* The rearranged view of Multilayer.
![multilayer_model1_rearranged](https://cloud.githubusercontent.com/assets/16559413/15565958/d1ffbdc0-233b-11e6-9f6c-6be9f3e28feb.png)

* The detailed information about the lists of sub component that make a particular service can be seen in this picture followed by a graph that gives a full view of all the possible dependencies that are affecting the health of a particular service, in this case, the green colored **Haproxy** is shown in detail. 
![multilayer_haproxy_model2_vm](https://cloud.githubusercontent.com/assets/16559413/15565963/dff0d3b0-233b-11e6-8d50-bfeb79a3c4d9.png)

* The Sub component that make up the service are showed large circles, and the dependent component contributing to it are shown in small circles. When the user click on the orange colored large circle, in this case **Haproxy Instance**, the user will be able to get a full view of all the possible dependencies and the health of the selected server as shown.
![multilayer_haproxy_model2_service_instance](https://cloud.githubusercontent.com/assets/16559413/15566023/3c62a862-233c-11e6-8a74-5fe846fc7ad6.png)

* In model 3 view, We can see the detailed topology in a tree format of particular service with all its dependencies.Here
for example we are looking into **haproxy service** model 3 view.
![multilayer_model3](https://cloud.githubusercontent.com/assets/16559413/15566121/bc371550-233c-11e6-8a3b-9b35f0f53769.png)
* We can see the cpu utilization and response times of particular nodes by clicking on them.
![multilayer_model3_cpu_util](https://cloud.githubusercontent.com/assets/16559413/15566153/e497a3e8-233c-11e6-8bbb-bd225b178454.png)
* response time.
![multilayer_model3_haproxy_responsetime](https://cloud.githubusercontent.com/assets/16559413/15566169/f18f4394-233c-11e6-8126-0609f3c09114.png)

* By clicking on Virtual Network tab,we can see the following view.We can see the number of nodes in the swarm cluster.
![virtualnetwork_1](https://cloud.githubusercontent.com/assets/16559413/15566248/5d89c7cc-233d-11e6-9f00-0a31d3c07faa.png)

* By clicking on the node, we can see the overall view of application ,like what services running in each node inside the cluster and also we can see status of service Cpu, memory and so on.
![virtualnetwork_2](https://cloud.githubusercontent.com/assets/16559413/15566325/e1639c80-233d-11e6-8f96-d55c787af21a.png)









