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