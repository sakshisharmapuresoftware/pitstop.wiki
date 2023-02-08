# 1. Quick Setup 

Pitstop services can be set up by using three methods one by running through docker-compose, Kubernetes and Service Mesh methods. To set up the services on AWS instances make some changes to make it work on AWS instances. Changes are mentioned below: - 

**1.**  **First clone the repository**  
``` 
# git clone https://github.com/EdwinVW/pitstop 
# cd pitstop/src/
```` 
**2.**  **Building the docker images**

 -  **Building arm64 maildev v1.1.0 image**

    **1.** git clone https://github.com/maildev/maildev/tree/v1.1.0

    **2.** cd maildev 

    **3.** vim Dockerfile (Modify the Dockerfile with below changes)

           ```
           diff --git a/Dockerfile b/Dockerfile
           index 91add17..4c677ce 100644
           --- a/Dockerfile
           +++ b/Dockerfile
           @@ -10,7 +10,8 @@ ADD package.json /usr/src/app/
           RUN npm install && \
           npm prune && \
           -    npm cache clean \
           +    npm cache clean --force && \
           +    npm cache verify \
                rm -rf /tmp/*
           ```

     **4.** docker build -t maildev-arm64:1.1.0 .


-  **Building rest of the docker images**

     ``` 
     # ./RebuildAllDockerImages.sh 
     ``` 
**3.**  **Push the images** 
- To test the micro-services over multiple methods, docker images must present in docker hub with the first two point mentioned in quick start section. To build the docker images refer to Building the docker images section of this wiki. Check all the images are created using this command ``` docker images | grep “name” ```. Now push all the images to your local docker hub repository using below mentioned command:-

     ```
     # docker tag maildev-arm64:1.1.0 <docker hub username>/maildev-arm64:1.1.0 && \
     docker rmi maildev-arm64:1.1.0 && docker push <docker hub username>/maildev-arm64:1.1.0
     
     # docker tag pitstop/webapp <docker hub username>/webapp && \
     docker rmi pitstop/webapp && docker push <docker hub username>/webapp

     # docker tag pitstop/invoiceservice <docker hub username>/invoiceservice && \
     docker rmi pitstop/invoiceservice && docker push <docker hub username>/invoiceservice

     # docker tag pitstop/auditlogservice <docker hub username>/auditlogservice && \
     docker rmi pitstop/auditlogservice && docker push <docker hub username>/auditlogservice

     # docker tag pitstop/notificationservice <docker hub username>/notificationservice && \
     docker rmi pitstop/notificationservice && docker push <docker hub username>/notificationservice

     # docker tag pitstop/vehiclemanagementapi <docker hub username>/vehiclemanagementapi && \
     docker rmi pitstop/vehiclemanagementapi && docker push <docker hub username>/vehiclemanagementapi

     # docker tag pitstop/customermanagementapi <docker hub username>/customermanagementapi && \
     docker rmi pitstop/customermanagementapi && docker push <docker hub username>/customermanagementapi
  
     # docker tag pitstop/workshopmanagementapi <docker hub username>/workshopmanagementapi && \
     docker rmi pitstop/workshopmanagementapi && docker push <docker hub username>/workshopmanagementapi

     # docker tag pitstop/timeservice <docker hub username>/timeservice && \
     docker rmi pitstop/timeservice && docker push <docker hub username>/timeservice

     # docker tag pitstop/workshopmanagementeventhandler <docker hub username>/workshopmanagementeventhandler && \
     docker rmi pitstop/workshopmanagementeventhandler && docker push <docker hub username>/workshopmanagementeventhandler
     ```

**4.**  **Now deploy the services** 

-  **Deploy services using docker-compose**

   To deploy the services using docker-compose first we need to install docker and docker-compose. Run the below-mentioned command to install docker and deploy the services. 
   ``` 
   # apt install docker.io docker-compose -y 
   # docker-compose up
   ``` 
   To test the application open UI in local browser:

   * **RabbitMQ** - ```http://ec2 instance IP:15672```
          
     ![Rabbitmq](https://user-images.githubusercontent.com/53863764/213411293-d02b1f2e-5c18-40c3-a454-0c837bafaad7.png)


   * **Pitstop webapp** - ```http://ec2 instance IP:7005```

     ![Pitstop_home](https://user-images.githubusercontent.com/53863764/213411389-83597b5f-c0cd-40d9-b4d6-a307840180cd.png)


   * **Maildev** - ```http://ec2 instance IP:4000```
 
     ![maildev](https://user-images.githubusercontent.com/53863764/213411421-56f590c9-1321-4ade-bf4e-2ce581ad2f55.png)


   * **Seq** - ```http://ec2 instance IP:5341```

     ![Seq](https://user-images.githubusercontent.com/53863764/213411467-096d07e1-4036-4da0-b734-269f1f77ca0b.png)

   **Note**:- Modify the docker-compose.yml file with the [these changes](https://github.com/ossdev07/ARMFAAS/issues/1348#issuecomment-1308816993) as maildev supports arm64 platform from 1.1.1 version and it runs on 1080 port without these changes the maildev UI will not work. 

-  **Deploy services using Kubernetes**

   * **EKS (Amazon Elastic Kubernetes Service)**

       To deploy the services on EKS first we need to create a cluster and install the required dependencies. Please refer [this document](https://github.com/zachlas/arm-software-developers-ads/blob/main/content/learning-paths/server-and-cloud/eks/cluster_deployment.md) for the same. After this run the below-mentioned command to deploy the services by going to the ```Pitstop/src/k8s``` directory and Checking the status of the application.

       ``` 
       # ./start-all.sh --nomesh 
       # kubectl get pods -n pitstop
       ``` 
       To test the application open UI in local browser:

       * **RabbitMQ** - ```http://ec2 instance IP:30001```

         ![rabbitmq](https://user-images.githubusercontent.com/53863764/216035162-1a1ebe8c-38af-4818-afc9-ddbbf8781a51.png)


       * **Pitstop webapp** - ```http://ec2 instance IP:31845```

         ![webapp](https://user-images.githubusercontent.com/53863764/216035175-818e1e32-50ef-4177-9b19-5f44807430c4.png)
     
       * **Maildev** - ```http://ec2 instance IP:30002```

         ![maildev_invoice_test_final](https://user-images.githubusercontent.com/53863764/216035204-a3396595-ad40-4e5e-b7a3-51eabf5f5a86.png)

       * **Seq** - ```http://ec2 instance IP:30003```

         ![seq](https://user-images.githubusercontent.com/53863764/216035259-3ca64a3e-c3cf-4f4e-9940-dbf6dccfbee9.png)

       **Note**:- Apply this [patch](https://github.com/sakshisharmapuresoftware/pitstop/blob/main/patch/my-patch.diff) before deploying the services as directly the pods will crash.

   * **AKS (Azure Kubernetes Service)**


       To deploy the services on AKS first we need to create a cluster and install the required dependencies. Please refer [this document](https://github.com/zachlas/arm-software-developers-ads/tree/main/content/learning-paths/server-and-cloud/aks) for the same. After this run the below-mentioned command to deploy the services by going to the ```Pitstop/src/k8s``` directory and Checking the status of the application.

       ``` 
       # ./start-all.sh --nomesh 
       # kubectl get pods -n pitstop
       ``` 

       To test the application open UI in local browser:

       * **RabbitMQ** - ```http://ec2 instance IP:30001```


       * **Pitstop webapp** - ```http://ec2 instance IP:7005```

     
       * **Maildev** - ```http://ec2 instance IP:30002```


       * **Seq** - ```http://ec2 instance IP:30003```