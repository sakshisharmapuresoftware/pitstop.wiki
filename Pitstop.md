# 1. Quick Setup 

Pitstop services can be set up by using three methods one by running through docker-compose, Kubernetes and Service Mesh methods. To set up the services on AWS instances make some changes to make it work on AWS instances. Changes are mentioned below: - 

**1.**  **First clone the repository**  
``` 
# git clone https://github.com/EdwinVW/pitstop 
# cd pitstop/src/
```` 
**2.**  **Building the docker images**

``` 
# ./RebuildAllDockerImages.sh 
``` 
**3.**  **Now deploy the services** 

-  **Deploy services using docker-compose**

   To deploy the services using docker-compose first we need to install docker and docker-compose. Run the below-mentioned command to install docker and deploy the services. 
   ``` 
   # apt install docker.io docker-compose -y 
   # docker-compose up
   ``` 

   **Note**:- Modify the docker-compose.yml file with the these changes as maildev supports arm64 platform from 1.1.1 version and it runs on 1080 port without these changes the maildev UI will not work. 

-  **Deploy services using Kubernetes**

   * **EKS (Amazon Elastic Kubernetes Service)**

       To deploy the services on EKS first we need to create a cluster and install the required dependencies. Please refer [this document](https://github.com/zachlas/arm-software-developers-ads/blob/main/content/learning-paths/server-and-cloud/eks/cluster_deployment.md) for the same. After this run the below-mentioned command to deploy the services by going to the ```Pitstop/src/k8s``` directory and Checking the status of the application.

       ``` 
       # ./start-all.sh --nomesh 
       # kubectl get pods -n pitstop
       ``` 
   * **AKS (Azure Kubernetes Service)**

       To deploy the services on AKS first we need to create a cluster and install the required dependencies. Please refer [this document](https://github.com/zachlas/arm-software-developers-ads/tree/main/content/learning-paths/server-and-cloud/aks) for the same. After this run the below-mentioned command to deploy the services by going to the ```Pitstop/src/k8s``` directory and Checking the status of the application.

       ``` 
       # ./start-all.sh --nomesh 
       # kubectl get pods -n pitstop
       ``` 
- **Deploy services on multiple instance using docker swarm**  

   - This method is used to deploy micro-services on multiple instances using docker swarm method. This method provide us auto load-balancing, high scalability and role-back a task. To proceed down this method follow the below mentioned steps: 
   - First create multiple ubuntu instances on aws. Make sure to add inbound rule mentioned [here](https://github.com/EdwinVW/pitstop/wiki/Testing%20the%20application) and add port 2377 for docker swarm. This step has to be done in all the instances.


   - Install docker and docker-compose in all the instances using below mentioned commands :-
     ```
     # sudo apt update
     # sudo apt install docker.io docker-compose -y
     ```
   - Now we will create the docker swarm cluster. First chose the any of the instance as manager/Master node and run below mentioned command: -
     ```
     # docker swarm init --advertise-addr <Manager node IP> 

     Swarm initialized: current node (iwjtf6u951g7rpx6ugkty3ksa) is now a manager.
   
      To add a worker to this swarm, run the following command:
         docker swarm join --token <TOKEN> <Manager Node IP>:2377

     To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
     ```
   - The token shown in the above output ```docker swarm join --token <TOKEN> <Manager Node IP>:2377```will be used to add worker nodes to the cluster. This command has to run on worker nodes.
   - Now check all the nodes are joined to master node using this command:-
     ```
     # docker node ls
     ID                            HOSTNAME           STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
     tjjddhf3ectsfv5lr2enhef9v     ip-172-31-17-87    Ready     Active                          20.10.12
     d0cifh3ioa3vv879smhgrrw1h     ip-172-31-19-51    Ready     Active                          20.10.12
     zcdbiw9x1ysudb4mi8yugzk0f     ip-172-31-21-184   Ready     Active                          20.10.12
     i0sl4nax4rthh53l3ppyxq1pt     ip-172-31-23-108   Ready     Active                          20.10.12
     sfsk4qmcuw25do9r2bk53nuqi *   ip-172-31-25-158   Ready     Active         Leader           20.10.12
     ```

   - Create a overlay network on with docker container are going to communicate from different nodes. Run this ```docker network create -d overlay testservice``` command to create a overlay network.
   - To deploy the micro-services over multiple instances, docker images must present in docker hub with the first two point mentioned in quick start section. To build the docker images refer to Building the docker images section of this wiki. Check all the images are created using this command ``` docker images | grep “pitstop” ```. Now push all the images to your local docker hub repository using below mentioned command:-

     ```
     # docker tag pitstop/webapp <docker hub username>/webapp && \
     docker rmi pitstop/webapp && docker push <docker hub username>/webapp
   
     # docker tag pitstop/invoiceservice <docker hub username>/invoiceservice && \
     docker rmi pitstop/invoiceservice && docker push <docker hub username>/invoiceservice
   
     # docker tag pitstop/auditlogservice <docker hub username>/auditlogservice && \
     docker rmi pitstop/auditlogservice && docker push <docker hub username>/auditlogservice

     # docker tag pitstop/notificationservice <docker hub username>/notificationservice && \
     docker rmi pitstop/notificationservice && docker push <docker hub username>/notificationservice

     # docker tag pitstop/customer-management-backend <docker hub username>/customer-management-backend && \
     docker rmi pitstop/customer-management-backend && docker push <docker hub username>/customer-management-backend

     # docker tag pitstop/customer-self-service-backend <docker hub username>/customer-self-service-backend && \
     docker rmi pitstop/customer-self-service-backend && docker push <docker hub username>/customer-self-service-backend

     # docker tag pitstop/policy-management-backend <docker hub username>/policy-management-backend && \
     docker rmi pitstop/policy-management-backend && docker push <docker hub username>/policy-management-backend

     # docker tag pitstop/risk-management-server <docker hub username>/risk-management-server && \
     docker rmi pitstop/risk-management-server && docker push <docker hub username>/risk-management-server
   
     # docker tag pitstop/spring-boot-admin <docker hub username>/spring-boot-admin && \
     docker rmi pitstop/spring-boot-admin && docker push <docker hub username>/spring-boot-admin
   
     # docker tag pitstoppitstop/eureka-server <docker hub username>/eureka-server && \
     docker rmi pitstop/eureka-server && docker push <docker hub username>/eureka-server
     ```
   - Now create a ```docker-compose-swarm.yml``` file. Make sure edit the the ```docker hub username```and master node name in ```constraints: [node.hostname !=<manager node name>]```  before saving the file.
     ```
     version: "3"
     services:
       spring-boot-admin:
         build: spring-boot-admin
         image: <docker hub username>/spring-boot-admin
         ports:
           - "9000:9000"
         networks:
               - testservice
         deploy:
           placement:
             constraints: [node.hostname != master]
   
       customer-core:
         build: customer-core
         image: <docker hub username>/customer-core
         environment:
           - "SPRING_BOOT_ADMIN_CLIENT_URL=http://spring-boot-admin:9000"
         ports:
           - "8110:8110"
         networks:
               - testservice
         deploy:
           placement:
             constraints: [node.hostname != master]
   
       customer-management-backend:
         build: customer-management-backend
         image: <docker hub username>/customer-management-backend
         depends_on:
           - customer-core
         environment:
           - "CUSTOMERCORE_BASEURL=http://customer-core:8110"
           - "SPRING_BOOT_ADMIN_CLIENT_URL=http://spring-boot-admin:9000"
         ports:
           - "8100:8100"
         networks:
               - testservice
         deploy:
           placement:
             constraints: [node.hostname != master]
   
       customer-management-frontend:
         build: customer-management-frontend
         image: <docker hub username>/customer-management-frontend
         depends_on:
           - customer-management-backend
         ports:
           - "3020:80"
         networks:
               - testservice
         deploy:
           placement:
             constraints: [node.hostname != master]
   
       policy-management-backend:
         build: policy-management-backend
         image: <docker hub username>/policy-management-backend
         depends_on:
           - customer-core
         environment:
           - "CUSTOMERCORE_BASEURL=http://customer-core:8110"
           - "SPRING_BOOT_ADMIN_CLIENT_URL=http://spring-boot-admin:9000"
         ports:
           - "8090:8090"
           - "61613:61613"
           - "61616:61616"
         networks:
               - testservice
         deploy:
           placement:
             constraints: [node.hostname != master]
   
       policy-management-frontend:
         build: policy-management-frontend
         image: <docker hub username>/policy-management-frontend
         depends_on:
           - policy-management-backend
         ports:
           - "3010:80"
         networks:
               - testservice
         deploy:
           placement:
             constraints: [node.hostname != master]
   
       customer-self-service-backend:
         build: customer-self-service-backend
         image: <docker hub username>/customer-self-service-backend
         depends_on:
           - customer-core
           - policy-management-backend
         environment:
           - "CUSTOMERCORE_BASEURL=http://customer-core:8110"
           - "POLICYMANAGEMENT_TCPBROKERBINDADDRESS=tcp://policy-management-backend:61616"
           - "SPRING_BOOT_ADMIN_CLIENT_URL=http://spring-boot-admin:9000"
         ports:
           - "8080:8080"
         networks:
               - testservice
         deploy:
           placement:
             constraints: [node.hostname != master]
   
       customer-self-service-frontend:
         build: customer-self-service-frontend
         image: <docker hub username>/customer-self-service-frontend
         depends_on:
           - customer-self-service-backend
           - customer-management-backend
           - policy-management-backend
         ports:
           - "3000:80"
         networks:
               - testservice
         deploy:
           placement:
             constraints: [node.hostname != master]
           
       risk-management-server:
         build: risk-management-server
         image: <docker hub username>/risk-management-server
         depends_on:
           - policy-management-backend
         environment:
           - "ACTIVEMQ_HOST=policy-management-backend"
           - "ACTIVEMQ_PORT=61613"
         ports:
           - "50051:50051"
         networks:
               - testservice
         deploy:
           placement:
             constraints: [node.hostname != master]
     networks:
       testservice:
         external:
           name: testservice
     ```

   - Now deploy the container over the docker swarm cluster using this ```docker stack deploy -c docker-compose.yml pitstop```.

   - Now check all the container are running by using below mentioned command:- 
     ```
     # docker stack ps pitstop
     ID             NAME                                        IMAGE                                          NODE       DESIRED STATE   CURRENT STATE                
     ERROR     PORTS
     n9s4kb696dfg   lakeside_customer-core.1                    odidev/customer-core:latest                    worker-2   Running         Running 2 minutes ago        
     lx39ldufj206   lakeside_customer-management-backend.1      odidev/customer-management-backend:latest      worker-5   Running         Running 2 minutes ago        
     5o9tecn0gaoq   lakeside_customer-management-frontend.1     odidev/customer-management-frontend:latest     worker-3   Running         Running 2 minutes ago        
     28i4cs0aporn   lakeside_customer-self-service-backend.1    odidev/customer-self-service-backend:latest    worker-3   Running         Running 2 minutes ago        
     vyyezwcce0zy   lakeside_customer-self-service-frontend.1   odidev/customer-self-service-frontend:latest   worker-4   Running         Running 2 minutes ago        
     tk46cna9rqgd   lakeside_policy-management-backend.1        odidev/policy-management-backend:latest        worker-1   Running         Running 2 minutes ago        
     1q4fuikc0k5h   lakeside_policy-management-frontend.1       odidev/policy-management-frontend:latest       worker-4   Running         Running 2 minutes ago        
     mu3au31kmlp6   lakeside_risk-management-server.1           odidev/risk-management-server:latest           worker-1   Running         Running about a minute ago   
     kixrotwx7qnu   lakeside_spring-boot-admin.1                odidev/spring-boot-admin:latest                worker-2   Running         Running 2 minutes ago        
     ```

   - Now check the UI on your local browser with ```https://<Any worker node IP>:<port of any service>```. 

Now open the services in the local browser using the ec2 instance IP and port on which the services are running**

| Services | URL |
| ------------- |:-------------:|
| RabbitMQ management dashboard| http://```ec2 instance IP```:15672 |
| MailDev inbox| http://```ec2 instance IP```:4000 |
| Seq logging console| http://```ec2 instance IP```:5341 |
| PitStop web-application| http://```ec2 instance IP```:7005 |