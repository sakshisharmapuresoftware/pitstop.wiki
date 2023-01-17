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

# 2. Features 

### 2.1.  Spring Boot Admin

Spring boot admin service is used to check all the backend services of lakeside mutual running in the system. This service runs on port ```9000``` and can be accessed using this ```http://<ec2-instance-IP>:9000``` URL on your local browser. 

<img src=https://user-images.githubusercontent.com/40816837/187664304-fcbc0431-b074-4160-8b38-8340d700caf5.png width=75%>

### 2.2. Customer Self Service Frontend


This service is for users/customers. Customer Self-service contains all the data and policies of the user and in this service, the user can apply for new policies also. To open this service on your local browser please open this ```http://<ec2-instance-IP>:3000``` URL. To interact with this service, the user must have an account. If the user doesn’t have an account, then the user can create an account for themselves by clicking on the signup button and by setting up the email and password. 

<img src=https://user-images.githubusercontent.com/40816837/187664817-2b64e925-e236-40a3-a5fc-3003b130e76f.png width=75%>
<img src=https://user-images.githubusercontent.com/40816837/187664823-8959188f-022c-4c3c-9576-ed54a2d29f82.png width=75%>

Now come to the login page and sign in. If you are logging in for the first time then a form will appear asking for your personal details. Fill in the form and click “OK”. 

<img src=https://user-images.githubusercontent.com/40816837/187665063-5d3f7311-6eba-4f69-90b8-010dd34e3a71.png width=75%>


After logging a profile page will appear which will show some policies associated with that user and there is one tab “My profile "which shows user details. In “My Policies” section users can apply for a new insurance policy by clicking “New Insurance Quote Request”. Users need to fill out the form in order to request a policy. This form will ask about the address, start date of the policy, what kind of policy you want, and the Deductible amount.

<img src=https://user-images.githubusercontent.com/40816837/187665378-bee47dfa-87b4-487a-99d0-1c165796f8a6.png width=75%>
<img src=https://user-images.githubusercontent.com/40816837/187665384-e9ab6e13-78c7-4ce1-9bc0-fd3d1ad2da2d.png width=75%>

  

After completing submitting the form come to the “my policy” section it will display you have applied for a policy. Users can apply for multiple policies.  

<img src=https://user-images.githubusercontent.com/40816837/187665600-0ff8a8be-8f2b-452b-a7b4-dc2207ca8744.png width=75%>
 

Once the policy is approved by the policy management admin than user needs to accept the policy by going inside the policy. After accepting the policy, it will appear in “my policy” section. Once the policy is created user cannot edit the policy on its own. They need to contact the admin to edit the policies.

### 2.3. Customer Management Frontend

This service is for the admins' end. This service is used to manage customers. In this service, the admin can check all the details of all the users and can communicate with the user. Customer management service run on ```http://<ec2-instance-IP>:3020```. In this service, the admin can edit the user's details also. 

<img src=https://user-images.githubusercontent.com/40816837/187670825-6f3c954a-ab38-4a4c-8f7b-16dae4aa9cc6.png width=75%>
<img src=https://user-images.githubusercontent.com/40816837/187670835-20b5178c-0cad-49f3-96c5-b9d443a4d7eb.png width=75%>

### 2.4. Policy Management Forntend

This admin service is used to manage all the policies associated with the user and also used to create services for the user directly. This service has three tabs “Policies”, “Insurance Quote Request” and Customers. The Policies tab will show all the policies you have created till now. 

<img src=https://user-images.githubusercontent.com/40816837/187671149-f1b14fc7-6836-471e-a17d-a20fcd94902f.png width=75%>

Insurance Quote Request will show all the requests raised by the users to create the policy. We can check all the details of requests raised by the user by clicking on “show details”. We can respond to that request by clicking on “respond” and setting up Insurance premium and policy limit inside the dialog box. 

<img src=https://user-images.githubusercontent.com/40816837/187671488-f1a3181a-e5a5-4c4e-b617-3a88026477d3.png width=75%>
<img src=https://user-images.githubusercontent.com/40816837/187671500-4581d39c-0aa1-439c-ae01-0f0c33cd3088.png width=75%>
<img src=https://user-images.githubusercontent.com/40816837/187671502-a54ee7ba-51ab-4a93-a143-ca0f48b42ba7.png width=75%>

Now, in the last tab “Customers” tab will show all customers and by clicking on “manage policy” we can check all the policies associated with that user and also the risk factor. We can also create, edit, and delete the policy form here also by going inside the “manage policy”. 

<img src=https://user-images.githubusercontent.com/40816837/187671797-4e8628f8-bcda-4357-a96f-ee309ff2e9e2.png width=75%>
<img src=https://user-images.githubusercontent.com/40816837/187899328-b4673de7-59a2-456e-89c6-7e5f5aa8b65e.png width=75%>

### 2.5. Eureka server

This server checks hardware configurations, available space, space used, etc. 
<img src=https://user-images.githubusercontent.com/40816837/187672009-0bd207a1-01fc-43eb-ae7d-f4673fa10fa0.png width=75%>
<img src=https://user-images.githubusercontent.com/40816837/187672012-643f7ffe-9e92-4f75-9ad0-cdb1c536a964.png width=75%>

### 2.6. Customer Core

The Customer Core manages the personal data about the individual customers (e.g., name, email, current address, etc.). It provides this data to the other components through an HTTP resource API. The Customer Core is a ```Spring Boot``` application and its dependencies are managed with ```Apache Maven```. By default, the Spring Boot application starts on port ```8110```. If this port is already used by a different application, you can change it in the ```src/main/resources/application.properties``` file.

### 2.7. Customer management backend service

The Customer Management backend provides an HTTP resource API for the Customer Self-Service frontend and the Customer Management frontend. The Customer Management backend is a ```Spring Boot application``` and its dependencies are managed with ```Apache Maven```. By default, the Spring Boot application starts on port ```8100```. If this port is already used by a different application, you can change it in the ```src/main/resources/application.properties``` file.

### 2.8. Customer self service backend service

The Customer Self-Service backend provides an HTTP resource API for the Customer Self-Service frontend. Additionally, it connects to an ActiveMQ broker provided by the Policy Management backend in order to process insurance quote requests. The Customer Self-Service backend is a Spring Boot application and its dependencies are managed with Apache Maven. By default, the Spring Boot application starts on port ```8080```. If this port is already used by a different application, you can change it in the ```src/main/resources/application.properties``` file.

### 2.9. Policy management backend service

The Policy Management backend provides an HTTP resource API for the Customer Self-Service frontend and the Policy Management frontend. It also sends change events to the Risk-Management server through an ActiveMQ message queue. Additionally, there are multiple message queues that are used to communicate with the Customer Self-Service backend in order to handle insurance quote requests. The Policy Management backend is a Spring Boot application and its dependencies are managed with Apache Maven. By default, the Spring Boot application starts on port ```8090```. Additionally, it provides an ActiveMQ message queue on port ```61613```. If any of these ports is already used by a different application, you can change it in the ```src/main/resources/application.properties``` file.

### 2.10. Risk Management server

The Risk Management service allows the staff of the Lakeside Mutual insurance to download a customer data report which helps them with risk assessments periodically. The Risk Management server is implemented in Node.js. The Risk Management server consumes Document Messages from the Policy Management backend through an ActiveMQ message queue. Therefore, you should make sure that the Policy Management backend is running while you are using the Risk Management service. Then, in the risk-management-server directory, run npm start to start the Risk Management server. The Policy Management backend puts a message on the ActiveMQ queue every time an insurance policy is created, updated or deleted. These messages are persisted in the file data/data.json. If this file does not exist yet, the Risk Management server will load the default data from the file data/initial-data.json. By default, the isk Management service application starts on port ```50051```.

# 3. Performance Testing using Locust.io

To run the locust first we need to install some dependencies to run the script. Please run the below mentioned commands to install the dependencies.

```
# sudo apt install python3-locust
# pip3 install locust
# pip3 install faker
```

### 3.1. Creating Multiple fake users using locust

First, we need to create a python file that will store the host IP and the number of users which we want to create.  Please use the below mentioned command to create a file. Make sure to put the ec2 instance IP in the host.

```
# cat <<EOF> environmentVariable.py
host = "<EC2 Instance IP>"
user = 20
EOF
```
Now create a python script that will create users. Please use the below mentioned script to create a python file with the name ```signUP.py```.

```
# cat <<EOF> signUP.py
import logging
import os.path
from locust import HttpUser, TaskSet, task, constant
from faker import Faker
import json
import environmentVariable

USERS = environmentVariable.user

fake = Faker()

def generator(number_of_records):
    CRED = []
    counter = 1
    for _ in range(number_of_records):
        CRED.append({"email": "admin" + str(counter) + "@example.com", "password": "1password",
                     "firstname": fake.first_name(), "lastname": fake.last_name(),
                     "streetAddress": fake.address(), "postalCode": fake.postcode(),
                     "city": fake.city(), "phoneNumber": fake.phone_number(),
                     "birthday": fake.date()})
        counter += 1
    with open('user_Credentials.json', 'w') as file:
        json.dump(CRED, file, indent=4)
    return CRED


if not os.path.exists("user_Credentials.json"):
    USER_CREDENTIALS = generator(USERS)
else:
    f = open("user_Credentials.json", "r")
    USER_CREDENTIALS = list(json.load(f))
    f.close()

class MyLoadTester(HttpUser):
    host = "http://" + environmentVariable.host + ":8080"

    wait_time = constant(1)
    email = "NOT_FOUND"
    password = "NOT_FOUND"
    firstname = "NOT_FOUND"
    lastname = "NOT_FOUND"
    streetAddress = "NOT_FOUND"
    postalCode = "NOT_FOUND"
    city = "NOT_FOUND"
    phoneNumber = "NOT_FOUND"
    birthday = "NOT_FOUND"
    value = "NOT FOUND"

    @task
    def on_start(self):
        if len(USER_CREDENTIALS) > 0:
            temp = USER_CREDENTIALS.pop()

            self.email = temp["email"]
            self.password = temp["password"]
            self.firstname = temp["firstname"]
            self.lastname = temp["lastname"]
            self.streetAddress = temp["streetAddress"]
            self.postalCode = temp["postalCode"]
            self.city = temp["city"]
            self.phoneNumber = temp["phoneNumber"]
            self.birthday = temp["birthday"]
            
        logging.info('Sign in with %s email and %s password', self.email, self.password)
        with  self.client.post("/auth/signup", json={'email': self.email, 'password': self.password},catch_response=True) as response:
            print(response.json())
            if ("email") in response.json():
                if response.status_code == 200:
                    response.success()
                    print(f"Partial account creation for {self.email}")
                else:
                    response.failure("HTTP 200 OK not received")
            else:
                response.failure("Failed to Create account")

        with  self.client.post("/auth", json={'email': self.email, 'password': self.password}, catch_response=True) as response2:
            print(response2.json())
            if ("token") in response2.json():
                if response2.status_code == 200:
                    response2.success()
                    print(f"Successfully logged in for {self.email}")
                    headers = {"X-Auth-Token": json.loads(response2.text)['token']}
                    json_data={"firstname": self.firstname,
                                                    "lastname": self.lastname,
                                                    "streetAddress": self.streetAddress,
                                                    "postalCode": self.postalCode,
                                                    "city": self.city,
                                                    "phoneNumber": self.phoneNumber,
                                                    "birthday": self.birthday}
                    with  self.client.post("/customers", json=json_data,headers=headers,catch_response=True) as response3:
                        print(response3.json())
                        if ("email") in response3.json():
                            if response3.status_code == 200:
                                response3.success()
                                print(f"Successfully created account for {self.email} with below deatils \n {response3.json()}")
                            else:
                                response3.failure("HTTP 200 OK not received")
                        else:
                            response3.failure("Valid response not returned")
                                                    
                else:
                    response2.failure("HTTP 200 OK not received")
            else:
                response2.failure("Failed to login")
EOF
```

This script will also store the credentials of all the users we have created using this script in ```user_Credentials.json```. This ```user_Credentials.json``` will be used by another test to login into the accounts. To run the script use below mentioned command to run the script.
```
# locust -f signUP.py
```

The service will open at port ```8089```. To view the locust open this ```http://<EC2-Instance IP>:8089``` URL in your local browser.

<img src=https://user-images.githubusercontent.com/40816837/191008139-29168f10-577c-46f4-b539-8a13ffe87e4e.png width=75%>

For this test, we have set the number of users as 100 and the swan rate to 20 you can also increase or decrease the value to change the load. After setting up the vales click on “Start swarming”. This will start the locust script.

<img src=https://user-images.githubusercontent.com/40816837/191008398-79aaac86-8e17-4399-a83b-6215ed7fb5df.png width=75%>

This UI is showing the results of load/performance testing of the Lakeside. 

To stop the test click on stop or ```ctrl+c``` in the terminal in with locust service running.

### 3.2. Locust script to view policy and request policy

To request or view the policy first we need to create the users by using [above script](https://github.com/ossdev07/ARMFAAS/wiki/Lakeside-Mutual/_edit#creating-multiple-fake-users-using-locust). After the creation of user we can view the user's policy and we can request them too. For this test, we will take use of ```user_Credentials.json``` file which has the details of users and will help to login into their accounts. Please use the below mentioned command to create a ```policy.py``` file.

```
# cat <<EOF> policy.py
from locust import task, TaskSet, HttpUser, constant
import json
from faker import Faker
from random import choice
import environmentVariable

fake = Faker()

ec2_instance_ip = environmentVariable.host

filename="user_Credentials.json"

with open(filename, 'r') as f:
   try:
       data = list(json.loads(f.read()))
   except json.decoder.JSONDecodeError:
       print('File is empty')

insuranceType = ["Health Insurance", "Car Insurance", "Life Insurance", "Home Insurance"]
deductibleAmount = [300, 500, 1000, 1500, 2000, 2500]

class MyLoadTester(HttpUser):
    host = "http://" + ec2_instance_ip
    wait_time = constant(1)
    email = "NOT_FOUND"
    password = "NOT_FOUND"
    firstname = "NOT_FOUND"
    lastname = "NOT_FOUND"
    streetAddress = "NOT_FOUND"
    postalCode = "NOT_FOUND"
    city = "NOT_FOUND"
    phoneNumber = "NOT_FOUND"
    birthday = "NOT_FOUND"
    value = "NOT FOUND"
    x_Auth_token = "NOT_FOUND"
    customer_ID = "NOT_FOUND"

    @task
    def on_start(self):
        random_user = choice(data)
        self.email = random_user["email"]
        self.password = random_user["password"]
        self.firstname = random_user["firstname"]
        self.lastname = random_user["lastname"]
        self.streetAddress = random_user["streetAddress"]
        self.postalCode = random_user["postalCode"]
        self.city = random_user["city"]
        self.phoneNumber = random_user["phoneNumber"]
        self.birthday = random_user["birthday"]

        with  self.client.post(":8080/auth", json={"email": random_user["email"], "password": random_user["password"]},catch_response=True) as response:
            print(response.json())
            if ("token") in response.json():
                if response.status_code == 200:
                    response.success()
                    self.x_Auth_token = json.loads(response.text)['token']
                else:
                    response.failure("HTTP 200 OK not received")
            else:
                response.failure("Failed to Create account")
        headers = {"X-Auth-Token": self.x_Auth_token}
        res2 = self.client.get(":8080/user", headers=headers, catch_response=True)
        self.customer_ID = json.loads(res2.text)["customerId"]

    @task
    def policies(self):
        res = self.client.get(":8090/customers/" + self.customer_ID + "/policies")
        print("--------------------------------------------------")
        print(f"Showing policy of {self.firstname} {self.lastname} with email {self.email}\n", json.loads(res.text))

    @task
    def policy_creation(self):
        customerInfo = {
            "customerId": self.customer_ID,
            "firstname": self.firstname,
            "lastname": self.lastname,
            "contactAddress": {
                "streetAddress": self.streetAddress,
                "postalCode": self.postalCode,
                "city": self.postalCode
            },
            "billingAddress": {
                "streetAddress": self.streetAddress,
                "postalCode": self.postalCode,
                "city": self.postalCode
            }
        }
        insuranceData = {
            "startDate": fake.date(),
            "insuranceType": choice(insuranceType),
            "deductible": {
                "amount": choice(deductibleAmount),
                "currency": "CHF"
            }
        }
        headers = {"X-Auth-Token": self.x_Auth_token}
        json_data={"statusHistory": [],
                    "customerInfo": customerInfo,
                    "insuranceOptions": insuranceData
                    }
        with  self.client.post(":8080/insurance-quote-requests",json=json_data,headers=headers,catch_response=True) as response2:
            if response2.status_code == 200:
                response2.success()
                print("--------------------------------------------------")
                print(f"Sucessfully requested policy for {self.firstname} {self.lastname} with email {self.email}\n", response2.json())
            else:
                response2.failure("HTTP 200 OK not received")
EOF
```

To run the script use below mentioned command to run the script.
```
# locust -f policy.py
```

The service will open at port ```8089```. To view the locust open this ```http://<EC2-Instance IP>:8089``` URL in your local browser. For this test, we have set the number of users as 1 and the swan rate to 1 you can also increase or decrease the value to change the load. After setting up the vales click on “Start swarming” and it will start the locust script. 

This UI is showing the results of load/performance testing of the Lakeside.

<img src=https://user-images.githubusercontent.com/40816837/191021260-24b8bc64-2363-4961-aca0-92cd4ff3d498.png width=75%> 

For more details about the user, some logs will be coming in the terminal which display which policy has been taken by the user and which policy has been requested by the user.

```
--------------------------------------------------
Logging with email admin10@example.com
--------------------------------------------------
policy has been requested by Christina Martin with email admin10@example.com
 {
  "id" : 413,
  "date" : "2022-09-19T12:48:59.620+00:00",
  "statusHistory" : [ {
    "date" : "2022-09-19T12:48:59.620+00:00",
    "status" : "REQUEST_SUBMITTED"
  } ],
  "customerInfo" : {
    "customerId" : "0a5wfknhf6",
    "firstname" : "Christina",
    "lastname" : "Martin",
    "contactAddress" : {
      "streetAddress" : "PSC 7323, Box 1006\nAPO AP 95264",
      "postalCode" : "66163",
      "city" : "66163"
    },
    "billingAddress" : {
      "streetAddress" : "PSC 7323, Box 1006\nAPO AP 95264",
      "postalCode" : "66163",
      "city" : "66163"
    }
  },
  "insuranceOptions" : {
    "startDate" : "2014-03-06",
    "insuranceType" : "Home Insurance",
    "deductible" : {
      "amount" : 500,
      "currency" : "CHF"
    }
  }
}
--------------------------------------------------
Logging with email admin7@example.com
--------------------------------------------------
policy has been requested by James Schmidt with email admin7@example.com
 {
  "id" : 419,
  "date" : "2022-09-19T12:48:59.745+00:00",
  "statusHistory" : [ {
    "date" : "2022-09-19T12:48:59.745+00:00",
    "status" : "REQUEST_SUBMITTED"
  } ],
  "customerInfo" : {
    "customerId" : "eufxmnums9",
    "firstname" : "James",
    "lastname" : "Schmidt",
    "contactAddress" : {
      "streetAddress" : "7126 Sean Junction\nJoannberg, CT 23237",
      "postalCode" : "12954",
      "city" : "12954"
    },
    "billingAddress" : {
      "streetAddress" : "7126 Sean Junction\nJoannberg, CT 23237",
      "postalCode" : "12954",
      "city" : "12954"
    }
  },
  "insuranceOptions" : {
    "startDate" : "1986-09-29",
    "insuranceType" : "Life Insurance",
    "deductible" : {
      "amount" : 2500,
      "currency" : "CHF"
    }
  }
}
--------------------------------------------------
Logging with email admin13@example.com
--------------------------------------------------
```

For the confirmation of the requested policies please go to this ```http://<ec2 Instance IP>:3010/insurance-quote-requests``` URL. You will be able to see all the requested policies.



<img src=https://user-images.githubusercontent.com/40816837/191022986-202e0380-be3a-4ade-91b4-21e186a023d6.png width=75%> 






