## **In search of the perfect software defined environment !!!**

The Environment currently setup at AWS is described here,

![AutoScale.png](https://github.com/airavata-courses/spring17-API-Server/blob/wiki-content/wiki-content/AutoScale.png)

There are many parts to this environment setup, lets break them into parts:
 
1. **AutoScaling Group:** We have used the autoscaling feature of AWS to handle fault tolerance with our spot instances, Since the spot instances are prone to go offline at any time, we need to set up a fault tolerant SDE to handle these scenario's, i.e automatically bring up a new instance with all the data and configuration for the api-server to run on instance start-up, in case a spot instance goes offline.

2. **Launch Configuration:** Every Autoscaling group is ideally assigned to launch configuration, essentially providing the group with all the configuration and the data to bring up a new instance. We have provided a launch script ([userdata.sh](https://github.com/airavata-courses/spring17-API-Server/blob/master/build-scripts/userdata.sh)), which basically sets up the newly booted system by installing the essentially software components to build, deploy and run the API-Server.

3. **Pre baked AMI (Amazon Machine Image):** Why ? Coz we need to setup the newly booted spot instances to work with our already configured CICD pipeline, and to accomplish that, the VM's should have access to Amazon access keys, which are brewed into the custom Linux OS image. This very setup is not the perfect, Ideally a secret management engine ([Vault](https://www.vaultproject.io/)) is used in production environment.

4. **Amazon spot instances:** Spot instances have been used to keep the costs low, and also test our soon to developed load balancer for api-gateway. The AutoScaling group will keep the instances alive until the bid price is less than the market price.

The Api-gateway repository is setup for CICD pipeline, and deploys the code on both instances upon GitHub commits. 

**The load balancer setup will be posted next.**